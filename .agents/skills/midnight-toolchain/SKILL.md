---
name: midnight-toolchain
description: Install and run the Midnight toolchain — Compact compiler, proof server via Docker, Node 22 — plus common commands like compact compile and troubleshooting. Use when setting up the environment, running the proof server, compiling contracts, or diagnosing toolchain errors.
---

# Midnight Toolchain

Full details: `docs/midnight-reference/01-toolchain-setup.md` and
`docs/midnight-reference/05-compilation-and-circuits.md`. Live source:
https://docs.midnight.network/getting-started/installation.md

## Status on this machine (checked 2026-07-06)

- Node v22.22.1, npm 10.9.4 — OK (nvm available)
- Docker 29.2.1 — OK (proof-server image not yet pulled)
- `compact` CLI 0.3.0 at `~/.local/bin/compact`, compiler 0.31.1 — OK
- yarn not installed (`npm install -g yarn` only if a starter repo requires it)

## Install / update commands (macOS, zsh)

```bash
# Compact toolchain (official installer)
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/midnightntwrk/compact/releases/latest/download/compact-installer.sh | sh
source ~/.zshrc

compact update             # update compiler to latest
compact --version          # dev tool version
compact compile --version  # compiler version

# Node 22 via nvm (already installed here)
nvm install 22 && nvm use 22
```

Do not install Docker Desktop from scripts — it's a manual download from
https://www.docker.com/products/docker-desktop/

## Proof server

Required for deploying/interacting with contracts (generates ZK proofs locally):

```bash
docker run -p 6300:6300 midnightntwrk/proof-server:latest midnight-proof-server -v
```

Runs on http://localhost:6300 — keep this port for wallet compatibility. Run in a separate
terminal (or `-d`). Not needed for plain compilation or circuit-level unit tests.

## Compile

```bash
compact compile <source>.compact managed/<name>
# success: Compiling N circuits:  circuit "..." (k=…, rows=…)
```

Outputs `managed/<name>/{compiler,contract,keys,zkir}`. Use `--skip-zk` while iterating to
skip slow key generation.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `compact: command not found` | `export PATH="$HOME/.compact/bin:$PATH"` then `source ~/.zshrc` |
| Proof server connection refused | Start Docker Desktop, wait for engine, retry |
| Port 6300 in use | Stop conflicting process or map `-p 6301:6300` (update app config) |
| Compiler errors | See https://docs.midnight.network/troubleshoot/compiler-errors.md and the midnight-compact skill |
