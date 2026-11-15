# Proxmox setup

## Network setup

```shell script
nano /etc/network/interfaces
```

```shell script
auto lo
iface lo inet loopback

iface nic0 inet manual

auto vmbr0
iface vmbr0 inet dhcp
        bridge-ports nic0
        bridge-stp off
        bridge-fd 0
source /etc/network/interfaces.d/*
```

## Setup SSH

```shell script
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
ssh root@127.0.0.1

ssh-keygen -t ed25519 -C "$(whoami)@$(hostname)" -q -N ""
# ssh-keygen -t rsa -b 4096 -C "$(whoami)@$(hostname)" -q -N ""
```

## Setup APT

### Disable enterprise repositories

```shell script
sed -i 's/^/# /' '/etc/apt/sources.list.d/pve-enterprise.sources'
sed -i 's/^/# /' '/etc/apt/sources.list.d/ceph.sources'
```

### Manage open repositories

```shell script
nano /etc/apt/sources.list.d/debian.sources
```

```shell script
Types: deb deb-src
URIs: http://deb.debian.org/debian
Suites: trixie trixie-updates
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb deb-src
URIs: http://security.debian.org/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```

## Install software

```shell script
apt update && apt install -y gnupg curl extrepo sudo unzip
```


## Deploy Terraform

```shell script
curl https://releases.hashicorp.com/terraform/1.17.2/terraform_1.17.2_linux_amd64.zip /tmp/
unzip /tmp/terraform_1.17.2_linux_amd64.zip -d /tmp/
mv -v /tmp/terraform /usr/bin/
```

## Create project

```shell script
ROLE_NAME="Terraform"

# nano /etc/environment

export TERRAFORM_USER_NAME="terraform@$(hostname)"
echo "TERRAFORM_USER_NAME=\"${TERRAFORM_USER_NAME}\"" | sudo tee -a /etc/environment

export TERRAFORM_TOKEN_NAME="tf-token"
echo "TERRAFORM_TOKEN_NAME=\"${TERRAFORM_TOKEN_NAME}\"" | sudo tee -a /etc/environment

export "HOST_IP=$(
    ip -4 -o addr show scope global \
    | awk '{print $4; exit}' \
    | cut -d/ -f1
)"
echo "HOST_IP=\"${HOST_IP}\"" | sudo tee -a /etc/environment

# export HTTPS_PROXY="socks5h://ip:port"
# echo "HTTPS_PROXY=\"${HTTPS_PROXY}\"" | sudo tee -a /etc/environment

export NO_PROXY="localhost,127.0.0.1,${HOST_IP}"
echo "NO_PROXY=\"${NO_PROXY}\"" | sudo tee -a /etc/environment

echo "Creating Proxmox role: $ROLE_NAME..."
# Note: VM.Monitor was removed in Proxmox VE 9+, so it is omitted for cross-version compatibility
pveum role add "$ROLE_NAME" -privs "\
Datastore.Allocate \
Datastore.AllocateSpace \
Datastore.AllocateTemplate \
Datastore.Audit \
Pool.Allocate \
SDN.Use \
Sys.Audit \
Sys.Console \
Sys.Modify \
VM.Allocate \
VM.Audit \
VM.Clone \
VM.Config.CDROM \
VM.Config.Cloudinit \
VM.Config.CPU \
VM.Config.Disk \
VM.Config.HWType \
VM.Config.Memory \
VM.Config.Network \
VM.Config.Options \
VM.GuestAgent.Audit \
VM.Migrate \
VM.PowerMgmt" 2>/dev/null \
|| echo "Role $ROLE_NAME already exists, skipping."

echo "Creating Proxmox user: $TERRAFORM_USER_NAME..."
pveum user add "$TERRAFORM_USER_NAME" --comment "Terraform Automation User" 2>/dev/null \
|| echo "User $TERRAFORM_USER_NAME already exists, skipping."

echo "Assigning role to user..."
pveum aclmod / -user "$TERRAFORM_USER_NAME" -role "$ROLE_NAME"

echo "Enabling snippets and import content types on local storage..."
pvesm set local --content backup,iso,vztmpl,snippets,import

export TERRAFORM_TOKEN_FILE="${HOME}/${TERRAFORM_USER_NAME}-${TERRAFORM_TOKEN_NAME}.txt"
pveum user token remove "${TERRAFORM_USER_NAME}" "${TERRAFORM_TOKEN_NAME}"
pveum user token add "${TERRAFORM_USER_NAME}" "${TERRAFORM_TOKEN_NAME}" --privsep 0 \
| tee "${TERRAFORM_TOKEN_FILE}"

export TERRAFORM_API_TOKEN="$(
    cat "${TERRAFORM_TOKEN_FILE}" \
    | awk -F'│' '/value/ {gsub(/ /, "", $3); val=$3} END { print val }'
)"
echo "TERRAFORM_API_TOKEN=\"${TERRAFORM_API_TOKEN}\"" | sudo tee -a /etc/environment

awk -F'│' '/value/ {gsub(/ /, "", $3); val=$3} END {print "TERRAFORM_API_TOKEN=\"" val "\""}' "${TERRAFORM_TOKEN_FILE}" \
| sudo tee -a /etc/environment



cat << EOF | tee main.tf

terraform {
  required_providers {
    proxmox = {
      source  = "bpg/proxmox"
      version = ">= 0.70.0"
    }
    cloudinit = {
      source  = "hashicorp/cloudinit"
      version = ">= 2.3.0"
    }
  }
}

provider "proxmox" {
  endpoint  = "https://${HOST_IP}:8006"
  api_token = "${TERRAFORM_USER_NAME}!${TERRAFORM_TOKEN_NAME}=${TERRAFORM_API_TOKEN}"
  insecure  = true

  ssh {
    agent    = false
    username = "root"
    private_key = file("${HOME}/.ssh/id_rsa")

    node {
      name    = "$(hostname)"
      address = "${HOST_IP}"
      port    = 22
    }
  }
}

# Get storage list
data "proxmox_datastores" "node_storage" {
  node_name = "$(hostname)"

  filters = {
    content_types = ["iso"]
  }
}

# Filter storages supporting ISO
locals {
  iso_datastores = [
    for ds in data.proxmox_datastores.node_storage.datastores :
    ds.id
  ]
}

# Get Ubuntu 26.04 Cloud Image
resource "proxmox_download_file" "ubuntu_cloud_image" {
  content_type = "import"
  datastore_id = local.iso_datastores[0]
  node_name    = "$(hostname)"
  url          = "https://cloud-images.ubuntu.com/resolute/current/resolute-server-cloudimg-amd64.img"
  file_name    = "resolute-server-cloudimg-amd64.qcow2"  # Rename img to qcow2
}

# Create cloud-init config
data "cloudinit_config" "user_data" {
  gzip          = false
  base64_encode = false

  part {
    content_type = "text/cloud-config"
    content      = <<-EOF
      #cloud-config
      hostname: ubuntu-srv-01
      fqdn: ubuntu-srv-01.cluster
      manage_etc_hosts: true
      preserve_hostname: false

      package_update: true
      packages:
        - qemu-guest-agent
      runcmd:
        - systemctl enable --now qemu-guest-agent
      users:
        - name: user
          sudo: ALL=(ALL) NOPASSWD:ALL
          shell: /bin/bash
          ssh_authorized_keys:
            - file("${HOME}/.ssh/id_rsa.pub")
    EOF
  }
}

# Create Cloud-Init конфиг to install and run QEMU Guest Agent
resource "proxmox_virtual_environment_file" "cloud_init_user_data" {
  content_type = "snippets"
  datastore_id = "local"
  node_name    = "$(hostname)"

  source_raw {
    file_name = "ubuntu-cloud-init.yaml"
    data      = data.cloudinit_config.user_data.rendered
  }
}

# Create VM with network and agent
resource "proxmox_virtual_environment_vm" "ubuntu_server" {
  name      = "ubuntu-srv-01"
  node_name = "$(hostname)"
  vm_id     = 200

  # Enable Proxmox QEMU Guest Agent integration
  agent {
    enabled = true
  }

  cpu {
    cores = 2
    type  = "host"
  }

  memory {
    dedicated = 2048
  }

  disk {
    datastore_id = "local-lvm"
    import_from  = proxmox_download_file.ubuntu_cloud_image.id
    interface    = "virtio0"
    size         = 20
    discard      = "on"
  }

  # Network interface (bridge)
  network_device {
    bridge = "vmbr0"
    model  = "virtio"
  }

  initialization {
    ip_config {
      ipv4 {
        address = "dhcp"
      }
    }

    user_account {
      username = "ubuntu"
      keys     = [trimspace(file("$HOME/.ssh/id_rsa.pub"))]
    }

    # Assign snippet to qemu-guest-agent
    user_data_file_id = proxmox_virtual_environment_file.cloud_init_user_data.id
  }

  operating_system {
    type = "l26"
  }
}

# Print DHCP IP after terraform apply
output "vm_ipv4_address" {
  description = "DHCP IP"
  value = try(proxmox_virtual_environment_vm.ubuntu_server.ipv4_addresses[1][0], "IP not assigned yet")
}

EOF

# terraform destroy -refresh=false
# terraform init --upgrade
terraform plan

TF_LOG=DEBUG \
TF_LOG_PATH="$(pwd)/terraform.log" \
terraform apply

# ls -lh /var/lib/vz/template/iso/
```
