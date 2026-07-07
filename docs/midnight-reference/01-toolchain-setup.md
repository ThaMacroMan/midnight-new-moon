# 01 — Toolchain Setup (macOS)

Source: [Install the toolchain](https://docs.midnight.network/getting-started/installation)
(fetched 2026-07-06). Development is supported on Linux and macOS.

## Prerequisites

- Google Chrome (for the Lace Midnight wallet extension)
- Visual Studio Code (optional, for the Compact extension)
- Docker Desktop: https://www.docker.com/products/docker-desktop/
- Node.js v22+ (use nvm: `nvm install 22 && nvm use 22`)

## Install the Compact toolchain

Official installer (pre-built binaries):

```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/midnightntwrk/compact/releases/latest/download/compact-installer.sh | sh
```

The installer adds Compact to your shell `PATH` (installs to `~/.local/bin` /
`~/.compact/bin`). Reload your shell:

```bash
source ~/.zshrc
```

Manual PATH fix if needed:

```bash
export PATH="$HOME/.compact/bin:$PATH"
```

Update the compiler to the latest version (downloads the newest compiler and sets it as default):

```bash
compact update
```

Verify:

```bash
compact --version          # version of the Compact dev tool (e.g. compact 0.3.0)
compact compile --version  # version of the compiler itself (e.g. 0.31.1)
which compact              # installation path
```

Note the two version numbers are different things: the `compact` CLI tool has its own
version (0.x), while the compiler it drives is versioned separately (0.31.x) and supports
Compact *language* version 0.23.

## Proof server (Docker)

The proof server generates zero-knowledge proofs locally so private data never leaves your
machine. It must be running to deploy or interact with contracts.

```bash
docker run -p 6300:6300 midnightntwrk/proof-server:latest midnight-proof-server -v
```

- Listens on http://localhost:6300 (port 6300 should not be changed for wallet use).
- The command occupies the terminal; run in a separate terminal or add `-d` for detached mode.
- To use it with the Lace Midnight wallet: **Settings » Midnight » Local (http://localhost:6300)**.
- The bboard tutorial pins a version: `midnightntwrk/proof-server:8.0.3`.

The proof server opens no outbound network connections; it only listens for local requests.

## VS Code extension (optional)

Download the [Compact VSIX package](https://raw.githubusercontent.com/midnight-ntwrk/releases/gh-pages/artifacts/vscode-extension/compact-0.2.13/compact-0.2.13.vsix)
then in VS Code: **Extensions → Install from VSIX**.

## Node and Indexer endpoints

Deploying and interacting with DApps requires a Midnight Node and Indexer. Public RPC
endpoints are listed in the [Latest Stable Release](https://docs.midnight.network/relnotes/overview#environments)
page. Preprod indexer example: `https://indexer.preprod.midnight.network/api/v4/graphql`.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `compact: command not found` | Add `$HOME/.compact/bin` to PATH and `source ~/.zshrc` |
| Proof server connection errors | Make sure Docker Desktop is running (steady icon) |
| `bind: address already in use` on 6300 | Stop the conflicting process, or `docker run -p 6301:6300 ...` and update your app config |
