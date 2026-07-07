# Midnight Development Reference — Index

Local, offline-friendly reference for Midnight blockchain development, compiled from the
official docs at [docs.midnight.network](https://docs.midnight.network) (fetched 2026-07-06)
and the `user-midnight` MCP server's syntax database.

> Tip: every page on docs.midnight.network is also available as raw markdown by appending
> `.md` to the path, e.g. `https://docs.midnight.network/getting-started/installation.md`.
> The full doc index lives at `https://docs.midnight.network/llms.txt`.

## Files

| File | Topic | Primary sources |
|------|-------|-----------------|
| [01-toolchain-setup.md](01-toolchain-setup.md) | Installing Compact, proof server, Node 22, Docker | `/getting-started/installation` |
| [02-compact-language.md](02-compact-language.md) | Compact syntax: pragma, types, circuits, common mistakes | MCP `midnight-get-latest-syntax`, `/compact/reference/writing` |
| [03-ledger-and-witnesses.md](03-ledger-and-witnesses.md) | Public ledger state vs private witnesses | `/compact/reference/writing`, `/develop/tutorial/building` |
| [04-disclose-and-privacy.md](04-disclose-and-privacy.md) | `disclose()` and explicit disclosure rules | `/compact/reference/explicit-disclosure` |
| [05-compilation-and-circuits.md](05-compilation-and-circuits.md) | `compact compile`, the `managed/` output, keys & zkir | `/compact/compilation-and-tooling/compiler-usage`, `/getting-started/hello-world` |
| [06-testing.md](06-testing.md) | Unit, integration, privacy, and negative tests | `/compact/test-and-debug` |
| [07-deployment-preprod.md](07-deployment-preprod.md) | Deploying to Preview/Preprod, wallets, tDUST faucet | `/guides/deploy-mn-app`, `/guides/acquire-tokens` |
| [08-midnight-js-sdk.md](08-midnight-js-sdk.md) | Midnight.js providers, deployContract, network IDs | `/guides/configure-providers` |

## Version snapshot (as of 2026-07-06)

- Compact developer tool (`compact` CLI): **0.3.0** installed locally; latest tool release `compact-v0.5.1`
- Compact compiler (`compact compile --version`): **0.31.1** (latest stable, released 2026-06-25)
- Compact language version: **0.23** (use `pragma language_version 0.23;`)
- Proof server Docker image: `midnightntwrk/proof-server:latest` (docs pin `8.0.3` in the bboard tutorial)
- Midnight.js API reference: v4.0.4; ledger v8.0.3
- Node.js requirement: **v22+**

## Fast verification tools

Before writing any Compact code, verify current syntax with the `user-midnight` MCP server:

- `midnight-get-latest-syntax` — authoritative syntax reference plus a `commonMistakes` list
- `midnight-get-version-info` (repo: `compact`) — latest compiler release and breaking changes
- `midnight-list-examples` — working example repos (counter, bboard, dex, games)

Note: the `user-midnight` MCP backend is community-maintained and marked deprecated in favor of
Kapa (`https://midnight.mcp.kapa.ai`) and Midnight Expert (`https://midnightntwrk.expert`);
its search tools may return empty results, but `midnight-get-latest-syntax`,
`midnight-get-version-info`, and its resources (`midnight://docs/*`) still work. The
`midnight-fetch-docs` live-fetch tool is often rate-limited (429) — prefer the `.md` URL trick above.
