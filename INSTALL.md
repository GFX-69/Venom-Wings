# Venom Wings Installation

Venom Wings is the Venom Panel node daemon (Pterodactyl Wings compatible).

## Requirements

- Linux x86_64 or arm64
- Docker installed and running
- A Venom Panel node created in Admin -> Nodes

## Quick Install (Recommended)

Use the Venom Panel **Node Installer**:

1. Panel Admin -> Nodes -> Venom Installer
2. **Local Node (same server):** click "Install Local Node + Start Wings"
3. **Remote VPS:** copy the generated install script and run it as root on the VPS

## Manual Install

### 1. Install Docker

```bash
curl -sSL https://get.docker.com/ | CHANNEL=stable bash
systemctl enable --now docker
```

### 2. Download Venom Wings

Replace `REPO_OWNER/REPO_NAME` with your Venom Wings repository.

```bash
ARCH=$(uname -m)
case "$ARCH" in
  x86_64) WARCH=amd64 ;;
  aarch64) WARCH=arm64 ;;
  *) echo "Unsupported arch: $ARCH"; exit 1 ;;
esac

curl -L -o /usr/local/bin/wings \
  "https://github.com/REPO_OWNER/REPO_NAME/releases/latest/download/wings_linux_${WARCH}"
chmod +x /usr/local/bin/wings
```

### 3. Configure

From Venom Panel node configuration page, copy the auto-deploy command, or run:

```bash
mkdir -p /etc/venom /var/lib/venom /var/log/venom /tmp/venom
# Legacy Pterodactyl path is also supported: /etc/pterodactyl/config.yml
wings configure --panel-url https://panel.example.com --token <TOKEN> --node <NODE_ID>
```

### 4. Systemd service

```bash
cat >/etc/systemd/system/venom-wings.service <<'UNIT'
[Unit]
Description=Venom Wings
After=docker.service
Requires=docker.service
PartOf=docker.service

[Service]
User=root
WorkingDirectory=/etc/venom
LimitNOFILE=4096
PIDFile=/var/run/wings/daemon.pid
ExecStart=/usr/local/bin/wings
Restart=on-failure
StartLimitInterval=180
StartLimitBurst=30
RestartSec=5s

[Install]
WantedBy=multi-user.target
UNIT

systemctl daemon-reload
systemctl enable --now venom-wings
```

## Compatibility Notes

- Venom Wings supports Venom paths (`/etc/venom`, `/var/lib/venom`) and legacy Pterodactyl paths (`/etc/pterodactyl`, `/var/lib/pterodactyl`) for existing installs.
- Existing Pterodactyl node configs work; Venom Panel generates compatible config.
- Binary name remains `wings` for compatibility; service can be named `venom-wings`.

## Build from source

```bash
go build -ldflags="-s -w" -trimpath -o wings wings.go
```
