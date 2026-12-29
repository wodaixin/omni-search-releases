# OmniSearch Releases (Linux x86_64)

Public binary release and auto-update channel for **OmniSearch (`omni`)**.

## Artifacts per Release
- `OmniSearch_amd64.AppImage` + `OmniSearch_amd64.AppImage.sig` — Desktop AppImage with Ed25519 signed in-app auto-updates
- `OmniSearch_amd64.deb` — Ubuntu / Debian installer package
- `omni-linux-x64.tar.gz` — CLI, background daemon, and MCP server bundle
- `latest.json` — Tauri v2 & CLI update manifest
- `SHA256SUMS.txt` — SHA-256 verification checksums

## Verify Downloads
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```
