# code-server for TerraMaster TOS

code-server provides VS Code in a browser. This repository contains offline TerraMaster packaging material only; no TerraMaster submission has been made.

- Upstream: https://github.com/coder/code-server
- Container image: `ghcr.io/linuxserver/code-server:4.140.0`
- License: GPL-3.0
- Architectures: `linux/amd64`, `linux/arm64`
- App IDs: `codeserver-extra-tnas`, `codeserver-extra-tnas-arm64`
- HTTP port: `8443`; example host port: `35563`
- Persistent configuration and workspace: `./config:/config`

Set a strong `PASSWORD` at deployment time. The repository deliberately contains no credential.
- Feedback: please open a GitHub Issue with the app version, architecture, logs, and reproduction steps.
- Package version: `1.0.2`
