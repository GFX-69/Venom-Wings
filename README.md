# Venom Wings

**Venom Wings** is the node daemon for **Venom Panel**. It is a customized, Pterodactyl Wings-compatible daemon that handles game server lifecycle, Docker containers, SFTP, backups, and real-time console communication.

> Based on [Pterodactyl Wings v1.13.5](https://github.com/pterodactyl/wings) and rebranded/customized for Venom Panel.

## Repository

- **GitHub:** https://github.com/GFX-69/Venom-Wings
- **Clone:**
  ```bash
  git clone https://github.com/GFX-69/Venom-Wings.git
  cd Venom-Wings
  ```

## Features

- **Server Control API** - start, stop, restart, reinstall, install, and manage servers
- **Docker Isolation** - each game server runs in its own Docker container
- **Built-in SFTP** - secure file access using panel credentials
- **Backups & Transfers** - local/S3 backup support and server transfer handling
- **Real-time Console** - websocket console/stats for panel UI
- **Venom Panel Compatible** - works with Venom Panel node configuration flow
- **Legacy Compatibility** - supports existing Pterodactyl-style config/data paths

## Requirements

| Requirement | Recommended |
|---|---|
| OS | Ubuntu 22.04/24.04, Debian 12, or compatible Linux |
| Arch | `amd64` or `arm64` |
| Docker | Latest stable Docker Engine |
| Panel | Venom Panel (or compatible Pterodactyl API panel) |
| Ports | `8080` (Wings API), `2022` (SFTP), game ports as needed |

## Quick Installation (Recommended: Venom Panel)

### A. Local Node (same machine as panel) — One Click

1. Open Venom Panel Admin: **Nodes → Venom Installer**.
2. Click **Install Local Node + Start Wings**.
3. The installer will:
   - create/ensure local node record
   - write Wings config
   - ensure Docker is running
   - start Venom Wings
   - add default allocations

### B. Remote VPS Node — Auto Script

1. In Venom Panel Admin, create/select the node.
2. Open **Nodes → Venom Installer** or node **Configuration** page.
3. Copy the generated remote install script/command.
4. Run on the remote VPS as root:

```bash
bash venom-node-install.sh
```

The remote script installs Docker (if missing), downloads Venom Wings, configures it using panel token, and sets up a systemd service.

## Manual Installation (Full Process)

### 1. Install dependencies

```bash
sudo apt update
sudo apt install -y curl tar
```

### 2. Install Docker

```bash
curl -sSL https://get.docker.com/ | CHANNEL=stable bash
sudo systemctl enable --now docker
```

Verify:

```bash
docker --version
docker info
```

### 3. Download Venom Wings binary

```bash
ARCH=$(uname -m)
case "$ARCH" in
  x86_64) WARCH=amd64 ;;
  aarch64|arm64) WARCH=arm64 ;;
  *) echo "Unsupported architecture: $ARCH"; exit 1 ;;
esac

sudo curl -L -o /usr/local/bin/wings \
  "https://github.com/GFX-69/Venom-Wings/releases/latest/download/wings_linux_${WARCH}"
sudo chmod +x /usr/local/bin/wings
```

Verify:

```bash
wings version
```

### 4. Create directories

```bash
sudo mkdir -p /etc/venom /var/lib/venom /var/log/venom /tmp/venom
# Legacy compatibility paths (optional but safe)
sudo mkdir -p /etc/pterodactyl /var/lib/pterodactyl /var/log/pterodactyl /tmp/pterodactyl
```

### 5. Configure node in Venom Panel

1. Go to **Admin → Nodes → Create New** (or use existing node).
2. Set FQDN/IP, ports, memory/disk, etc.
3. Open node **Configuration** tab.
4. Use the generated auto-deploy command. Example:

```bash
sudo wings configure --panel-url https://panel.example.com --token <NODE_TOKEN> --node <NODE_ID>
```

If panel uses HTTP/local test environment, add `--allow-insecure` as shown by panel.

Config file location:
- Primary: `/etc/venom/config.yml`
- Legacy supported: `/etc/pterodactyl/config.yml`

### 6. Create systemd service

```bash
sudo tee /etc/systemd/system/venom-wings.service > /dev/null <<'UNIT'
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
ExecStart=/usr/local/bin/wings --config=/etc/venom/config.yml
Restart=on-failure
StartLimitInterval=180
StartLimitBurst=30
RestartSec=5s

[Install]
WantedBy=multi-user.target
UNIT

sudo systemctl daemon-reload
sudo systemctl enable --now venom-wings
```

### 7. Check status

```bash
sudo systemctl status venom-wings --no-pager
sudo journalctl -u venom-wings -f
```

Wings API test (401/200 depending on auth is normal):

```bash
curl -i http://127.0.0.1:8080/api/system
```

## Updating Venom Wings

```bash
sudo systemctl stop venom-wings
ARCH=$(uname -m)
case "$ARCH" in x86_64) WARCH=amd64 ;; aarch64|arm64) WARCH=arm64 ;; esac
sudo curl -L -o /usr/local/bin/wings \
  "https://github.com/GFX-69/Venom-Wings/releases/latest/download/wings_linux_${WARCH}"
sudo chmod +x /usr/local/bin/wings
sudo systemctl start venom-wings
wings version
```

## Build From Source

```bash
git clone https://github.com/GFX-69/Venom-Wings.git
cd Venom-Wings

# Go 1.27+ recommended (see go.mod)
CGO_ENABLED=0 go build -ldflags="-s -w -X github.com/venompanel/wings/system.Version=dev" -trimpath -o wings wings.go
./wings version
```

### Cross-build

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -trimpath -o build/wings_linux_amd64 wings.go
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -ldflags="-s -w" -trimpath -o build/wings_linux_arm64 wings.go
```

## Docker Compose (optional)

See [`docker-compose.example.yml`](./docker-compose.example.yml). Adjust image/path/config to your Venom setup before use.

## Compatibility Notes

- **Venom-branded, Wings-compatible.** The daemon is rebranded for Venom, but keeps Pterodactyl Wings API/config behavior for compatibility.
- **Binary name:** `wings` (for compatibility). Service name can be `venom-wings`.
- **Config paths:** prefers `/etc/venom/config.yml`, also supports legacy `/etc/pterodactyl/config.yml`.
- **Data paths:** can use Venom paths (`/var/lib/venom/...`) or legacy Pterodactyl paths depending on config.

## Troubleshooting

- **Wings won't start:** check `journalctl -u venom-wings -n 200 --no-pager` and `/var/log/venom/wings.log` (or legacy log path).
- **Panel can't reach node:** verify firewall allows node daemon port (default `8080`) and SFTP port (`2022`).
- **SSL/FQDN issues:** use valid FQDN + HTTPS in production; for local HTTP testing, panel-generated configure command may include `--allow-insecure`.
- **Docker errors:** ensure Docker service is running and user/root has Docker access.

## License

MIT License. Based on Pterodactyl Wings by Dane Everitt & Contributors. See [LICENSE](./LICENSE).
