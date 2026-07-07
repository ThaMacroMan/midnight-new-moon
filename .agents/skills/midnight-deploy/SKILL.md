---
name: midnight-deploy
description: Deploy Compact contracts to Midnight Preview/Preprod testnets — wallets, tNIGHT faucet, tDUST generation, proof server, and obtaining the contract address. Use when deploying contracts, funding wallets, configuring networks, or verifying deployments on a block explorer.
---

# Deploying to Midnight Testnets

Full details: `docs/midnight-reference/07-deployment-preprod.md` and
`docs/midnight-reference/08-midnight-js-sdk.md`. Live sources:
https://docs.midnight.network/guides/deploy-mn-app.md and
https://docs.midnight.network/guides/acquire-tokens.md

## Preconditions

1. Contract compiled (`managed/<name>/` populated with `keys/` and `zkir/`).
2. Proof server running locally: `docker run -p 6300:6300 midnightntwrk/proof-server:latest midnight-proof-server -v`
3. A funded wallet on the target network (see funding below).

## Funding (two stages — do not skip delegation)

1. **tNIGHT from faucet**: paste the wallet's *Unshielded* address into
   - Preprod: https://midnight-tmnight-preprod.nethermind.dev/
   - Preview: https://midnight-tmnight-preview.nethermind.dev/
   (1000 tNIGHT arrives in ~2 min)
2. **Delegate to generate tDUST**: transactions are paid in tDUST, generated only after the
   delegation transaction confirms. `Wallet.InsufficientFunds` means tDUST is still zero —
   wait for a non-zero tDUST balance before deploying.

## Deployment routes

**Route A — hello-world starter** (github.com/midnightntwrk/example-hello-world):

```bash
cp .env.preprod.example .env.preprod   # set ONE of MIDNIGHT_PREPROD_MNEMONIC / MIDNIGHT_PREPROD_SEED
yarn proof:up                          # separate terminal
yarn test:preprod                      # syncs wallet, deploys, calls storeMessage
```

**Route B — create-mn-app scaffold**:

```bash
npm run setup -- --network preprod     # generates wallet + prints faucet URL on first run
npm run cli                            # interact; address stored in .midnight-state.json
```

## The contract address (Level 1 deliverable)

Success logs contain: `Contract deployed at: <64-hex address>`. Screenshot it, then verify
on an explorer (screenshot that too):

- https://preprod.midnightexplorer.com/
- https://midnight-preprod.subscan.io/

## Gotchas

- First Preprod wallet sync can take a long time; raise timeout with
  `MIDNIGHT_SYNC_TIMEOUT_MS=7200000 yarn test:preprod`.
- Never commit wallet secrets: `.env.preprod`, `.env.preview`, seeds/mnemonics,
  `.midnight-state.json` are all gitignored — keep them that way.
- `setNetworkId('preprod')` must be called before initializing any Midnight.js providers.
- Deployment takes ~20–30 s once funded; always `await tx.wait()` before reading state.
