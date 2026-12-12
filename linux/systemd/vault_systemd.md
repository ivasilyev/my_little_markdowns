# Deploy tool

## Prepare environment

```shell script
echo "Export variables"
export TOOL_NAME="vault"
export USER_NAME="user"
export TOOL_PORT="8200"

export TOOL_DIR="/opt/${TOOL_NAME}/"
export TOOL_DATA_DIR="${TOOL_DIR}data"
export TOOL_CFG="${TOOL_DIR}${TOOL_NAME}.hcl"
export TOOL_SCRIPT="${TOOL_DIR}${TOOL_NAME}.sh"
export TOOL_SERVICE="/etc/systemd/system/${TOOL_NAME}.service"

sudo mkdir -pv "${TOOL_DIR}" "${TOOL_DATA_DIR}"
sudo chmod -Rv 777 "${TOOL_DIR}"
```

## Configure and start tool

```shell script
echo "Create ${TOOL_NAME} configuration file"
cat <<EOF | sudo tee "${TOOL_CFG}"
ui            = true
disable_mlock = true

storage "raft" {
  path    = "${TOOL_DATA_DIR}"
  node_id = "node1"
}

listener "tcp" {
  address     = "0.0.0.0:${TOOL_PORT}"
  tls_disable = 1
}

api_addr     = "http://127.0.0.1:${TOOL_PORT}"
cluster_addr = "https://127.0.0.1:8201"
EOF


echo "Create ${TOOL_NAME} routine script"
cat <<EOF | sudo tee "${TOOL_SCRIPT}"
#!/usr/bin/env bash
cd "${TOOL_DIR}"
./vault server -config="${TOOL_CFG}"
EOF

sudo chmod a+x "${TOOL_SCRIPT}"


echo "Create ${TOOL_NAME} system service"
cat <<EOF | sudo tee "${TOOL_SERVICE}"
[Unit]
Description="HashiCorp Vault - A tool for managing secrets"
Documentation=https://hashicorp.com
Requires=network-online.target
After=network-online.target
ConditionFileNotEmpty=${TOOL_CFG}

[Service]
Type=simple
User=${USER_NAME}
Group=${USER_NAME}
ProtectSystem=full
ProtectHome=read-only
PrivateTmp=yes
PrivateDevices=yes
SecureBits=keep-caps
AmbientCapabilities=CAP_IPC_LOCK
CapabilityBoundingSet=CAP_SYSLOG CAP_IPC_LOCK
NoNewPrivileges=yes
ExecStart=/usr/bin/env bash "${TOOL_SCRIPT}"
ExecReload=/bin/kill --signal HUP \$MAINPID
KillMode=process
KillSignal=SIGINT
Restart=on-failure
RestartSec=5
TimeoutStopSec=30
LimitNOFILE=65536
LimitMEMLOCK=infinity
SyslogIdentifier=${TOOL_NAME}

[Install]
WantedBy=multi-user.target
EOF


echo "Activate ${TOOL_NAME} service"
sudo systemctl daemon-reload
sudo systemctl enable "${TOOL_NAME}.service"
sudo systemctl restart "${TOOL_NAME}.service"
sleep 3
sudo systemctl status "${TOOL_NAME}.service"


echo "Enable access to ${TOOL_PORT} (HTTP API / UI)"
sudo ufw allow proto tcp to 0.0.0.0/0 port "${TOOL_PORT}" comment "${TOOL_NAME} TCP HTTP API / UI"

echo "Enable access to 8201 (Cluster communication)"
sudo ufw allow proto tcp to 0.0.0.0/0 port 8201 comment "${TOOL_NAME} TCP Cluster"

sudo ufw --force disable
sudo ufw --force enable
sudo ufw status verbose


echo "Check ${TOOL_NAME} service"
export VAULT_ADDR="http://127.0.0.1:${TOOL_PORT}"
curl -s "${VAULT_ADDR}/v1/sys/health"
sudo lsof -i -P -n | grep "${TOOL_PORT}"
pgrep "${TOOL_NAME}"
```
