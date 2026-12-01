# Venom Wings

Venom Wings is the Venom Panel server control plane daemon. It is a customized, Pterodactyl Wings-compatible daemon branded for Venom Panel.

## Features

- HTTP API for server lifecycle, console, files, backups, and stats
- Built-in SFTP server
- Docker-based game server isolation
- Compatible with Venom Panel / Pterodactyl Panel node API
- Supports Venom and legacy Pterodactyl config/data paths

## Install

See [INSTALL.md](./INSTALL.md).

## Build

```bash
go build -ldflags="-s -w -X github.com/venompanel/wings/system.Version=dev" -trimpath -o wings wings.go
```

## Release binaries

GitHub Actions release workflow builds:

- `wings_linux_amd64`
- `wings_linux_arm64`

## License

MIT. Based on Pterodactyl Wings by Dane Everitt & Contributors.
