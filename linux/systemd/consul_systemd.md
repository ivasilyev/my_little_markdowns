# Deploy tool

## Prepare environment

```shell script
echo Export variables
export TOOL_NAME="consul"
export USER_NAME="user"

export TOOL_DIR="/opt/${TOOL_NAME}/"
export TOOL_DATA_DIR="${TOOL_DIR}data"
export TOOL_CFG="${TOOL_DIR}consul.hcl"
export TOOL_SCRIPT="${TOOL_DIR}${TOOL_NAME}.sh"
export TOOL_SERVICE="/etc/systemd/system/${TOOL_NAME}.service"

sudo mkdir -pv "${TOOL_DIR}" "${TOOL_DATA_DIR}"
sudo chmod -Rv 777 "${TOOL_DIR}"
```

## Configure and start tool

```shell script
echo Create ${TOOL_NAME} configuration file
cat <<EOF | sudo tee "${TOOL_CFG}"
datacenter = "dc1"
data_dir   = "${TOOL_DATA_DIR}"
server     = true
bootstrap_expect = 1
ui_config {
  enabled = true
}
client_addr = "0.0.0.0"
bind_addr   = "127.0.0.1"
EOF
# nano "${TOOL_CFG}"



echo Create ${TOOL_NAME} routine script
cat <<EOF | sudo tee "${TOOL_SCRIPT}"
#!/usr/bin/env bash
# bash "${TOOL_SCRIPT}"

cd "${TOOL_DIR}"

./consul agent -config-file="${TOOL_CFG}"
EOF

sudo chmod a+x "${TOOL_SCRIPT}"
# nano "${TOOL_SCRIPT}"



echo "Create ${TOOL_NAME} system service"
cat <<EOF | sudo tee "${TOOL_SERVICE}"
[Unit]
Description=HashiCorp Consul - A service mesh solution
Documentation=https://hashicorp.com
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=${USER_NAME}
Group=${USER_NAME}
ExecStart=/usr/bin/env bash "${TOOL_SCRIPT}"
ExecReload=/bin/kill --signal HUP \$MAINPID
SyslogIdentifier=${TOOL_NAME}
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

# nano "${TOOL_SERVICE}"



echo Activate ${TOOL_NAME} service
sudo systemctl daemon-reload
sudo systemctl enable "${TOOL_NAME}.service"
sudo systemctl restart "${TOOL_NAME}.service"
sleep 3
sudo systemctl status "${TOOL_NAME}.service"



echo "Enable access to 8300 (Server RPC)"
sudo ufw allow proto tcp to 0.0.0.0/0 port 8300 comment "${TOOL_NAME} TCP Server RPC"

echo "Enable access to 8301 (LAN Serf)"
sudo ufw allow proto tcp to 0.0.0.0/0 port 8301 comment "${TOOL_NAME} TCP LAN Serf"
sudo ufw allow proto udp to 0.0.0.0/0 port 8301 comment "${TOOL_NAME} UDP LAN Serf"

echo "Enable access to 8302 (WAN Serf)"
sudo ufw allow proto tcp to 0.0.0.0/0 port 8302 comment "${TOOL_NAME} TCP WAN Serf"
sudo ufw allow proto udp to 0.0.0.0/0 port 8302 comment "${TOOL_NAME} UDP WAN Serf"

echo "Enable access to 8500 (HTTP API / UI)"
sudo ufw allow proto tcp to 0.0.0.0/0 port 8500 comment "${TOOL_NAME} TCP HTTP API / UI"

echo "Enable access to 8503 (gRPC TLS)"
sudo ufw allow proto tcp to 0.0.0.0/0 port 8503 comment "${TOOL_NAME} TCP gRPC TLS"

echo "Enable access to 8600 (DNS)"
sudo ufw allow proto tcp to 0.0.0.0/0 port 8600 comment "${TOOL_NAME} TCP DNS"
sudo ufw allow proto udp to 0.0.0.0/0 port 8600 comment "${TOOL_NAME} UDP DNS"

sudo ufw --force disable
sudo ufw --force enable
sudo ufw status verbose



echo Check ${TOOL_NAME} service
curl "http://localhost:${TOOL_PORT}"
sudo lsof -i -P -n | grep "${TOOL_PORT}"
pgrep "${TOOL_NAME}"
```
