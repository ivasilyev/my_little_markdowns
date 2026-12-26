# Deploy `youtube-dl-bindings`

## Prepare environment

```shell script
echo Export variables
export TOOL_NAME="youtube-dl-bindings"
export USER_NAME="$(whoami)"  # gid/pid = 1000
export TOOL_PORT=8090
export TOOL_DIR="/opt/${TOOL_NAME}/"
export TOOL_DATA_DIR="/data/${TOOL_NAME}/"
export TOOL_CFG="${TOOL_DIR}config.json"
export TOOL_SCRIPT="${TOOL_DIR}${TOOL_NAME}.sh"
export TOOL_SERVICE="/etc/systemd/system/${TOOL_NAME}.service"
export IMG="ghcr.io/ivasilyev/youtube-dl-bindings:latest"

echo Create directories
sudo rm \
    --force \
    --recursive \
    --verbose \
    "${TOOL_DIR}"
sudo mkdir \
    --parent \
    --mode 0755 \
    --verbose \
    "${TOOL_DIR}" \
    "${TOOL_DATA_DIR}"
sudo touch "${TOOL_CFG}"
sudo chown \
    --recursive \
    --verbose \
    "$(id --user "${USER_NAME}"):$(id --group "${USER_NAME}")" \
    "${TOOL_DIR}"
```

## Configure and start tool

```shell script
echo Create ${TOOL_NAME} configuration file
touch "${TOOL_CFG}"
# nano "${TOOL_CFG}"

echo Create ${TOOL_NAME} routine script
cat <<EOF | sudo tee "${TOOL_SCRIPT}"
#!/usr/bin/env bash
# bash "${TOOL_SCRIPT}"
export TOOL_NAME="${TOOL_NAME}"
export TOOL_DATA_DIR="${TOOL_DATA_DIR}"
export TOOL_CFG="${TOOL_CFG}"
export TOOL_PORT="${TOOL_PORT}"
export USER_NAME="${USER_NAME}"

export IMG="${IMG}"
docker pull "\${IMG}"
docker run \\
    --env "LOGGING_LEVEL=info" \\
    --env "TOOL_DATA_DIR=\${TOOL_DATA_DIR}" \\
    --env "TOOL_PORT=\${TOOL_PORT}" \\
    --name "\${TOOL_NAME}" \\
    --publish "\${TOOL_PORT}:\${TOOL_PORT}/tcp" \\
    --rm \\
    --volume "\${TOOL_CFG}:/opt/youtube-dl-bindings/config.json" \\
    --volume "\${TOOL_DATA_DIR}:\${TOOL_DATA_DIR}" \\
    --user "\$(id --user "\${USER_NAME}")" \\
    "\${IMG}"
EOF

sudo chmod a+x "${TOOL_SCRIPT}"
# nano "${TOOL_SCRIPT}"



echo Create ${TOOL_NAME} system service
cat <<EOF | sudo tee "${TOOL_SERVICE}"
[Unit]
Description=${TOOL_NAME}
Documentation=https://google.com
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=${USER_NAME}
ExecReload=/usr/bin/env docker stop "${TOOL_NAME}"; /usr/bin/env kill -s SIGTERM \$MAINPID
ExecStart=/usr/bin/env bash "${TOOL_SCRIPT}"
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



echo Enable access to ${TOOL_PORT}
sudo ufw allow proto tcp to 0.0.0.0/0 port ${TOOL_PORT} comment "${TOOL_NAME} server listen port"
sudo ufw --force disable
sudo ufw --force enable
sudo ufw status verbose



echo Check ${TOOL_NAME} service
curl "http://localhost:${TOOL_PORT}"
sudo lsof -i -P -n | grep "${TOOL_PORT}"
pgrep "${TOOL_NAME}"
```
