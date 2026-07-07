# Setup — macOS (zsh)

Exact install commands for this machine (macOS, zsh). Based on the official
[Install the toolchain](https://docs.midnight.network/getting-started/installation) guide;
a fuller local copy lives in [docs/midnight-reference/01-toolchain-setup.md](docs/midnight-reference/01-toolchain-setup.md).

## Toolchain status on this machine (checked 2026-07-06)

| Tool | Required | Installed | Status |
|------|----------|-----------|--------|
| Node.js | v22+ | v22.22.1 (nvm available) | ✅ |
| npm | any recent | 10.9.4 | ✅ |
| Docker | Desktop w/ Compose v2 | 29.2.1 | ✅ |
| `compact` CLI | latest | 0.3.0 (`~/.local/bin/compact`) | ✅ |
| Compact compiler | 0.31.x | 0.31.1 (`compact compile --version`) | ✅ |
| Proof server image | `midnightntwrk/proof-server` | not pulled yet | ⬜ pulls on first `docker run` |
| yarn | only for some starter repos | not installed | ⬜ optional |

## 1. Node.js 22

Already installed. If ever missing:

```bash
nvm install 22
nvm use 22
node --version   # v22.x
```

## 2. Docker Desktop

Already installed (29.2.1). If ever missing, download manually from
https://www.docker.com/products/docker-desktop/ — then start it and wait for the engine
before running the proof server.

## 3. Compact toolchain

Already installed. To install fresh or update:

```bash
# install
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/midnightntwrk/compact/releases/latest/download/compact-installer.sh | sh
source ~/.zshrc

# update compiler to latest
compact update

# verify
compact --version          # dev tool (e.g. compact 0.3.0)
compact compile --version  # compiler (e.g. 0.31.1)
which compact
```

If `compact: command not found`: `export PATH="$HOME/.compact/bin:$PATH"` in `~/.zshrc`.

## 4. Proof server

Run in a separate terminal whenever deploying or interacting with contracts (first run
pulls the image):

```bash
docker run -p 6300:6300 midnightntwrk/proof-server:latest midnight-proof-server -v
```

Verify: logs show it listening at http://localhost:6300. Keep port 6300 (required by Lace).

## 5. Optional extras

```bash
npm install -g yarn        # only if using a yarn-based starter (example-hello-world uses yarn)
```

- Compact VS Code extension: [VSIX download](https://raw.githubusercontent.com/midnight-ntwrk/releases/gh-pages/artifacts/vscode-extension/compact-0.2.13/compact-0.2.13.vsix)
  → VS Code → Extensions → Install from VSIX.
- Lace Midnight wallet (Chrome extension) for browser flows; set proof server to
  Local (http://localhost:6300) in Settings » Midnight.

## 6. Compile loop

```bash
compact compile contracts/<name>.compact contracts/managed/<name>
# success looks like:
#   Compiling 1 circuits:
#     circuit "storeMessage" (k=6, rows=26)
```

Add `--skip-zk` while iterating to skip slow proving-key generation.
