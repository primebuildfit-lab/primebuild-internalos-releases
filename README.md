# PrimeBuild Internal OS — Release channel

Distribution channel for the **PrimeBuild Internal OS** desktop app (Tauri 2).

This repository contains **no source code** — only signed release assets consumed
by the official Tauri auto-updater:

| Asset | Purpose |
| --- | --- |
| `PrimeBuild.Internal.OS_<version>_x64-setup.exe` | NSIS installer (also the updater artifact) |
| `*.exe.sig` | minisign signature of the installer |
| `latest.json` | Update manifest read by the app |

The app checks `releases/latest/download/latest.json` over HTTPS and refuses any
artifact whose signature does not verify against the public key `7FA6B1A2CE7D6050`
embedded in the app.