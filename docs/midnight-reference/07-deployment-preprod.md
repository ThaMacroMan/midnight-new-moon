# 07 — Deployment to Preview/Preprod, Wallets, and the Faucet

Sources: [Deploy the hello world contract](https://docs.midnight.network/guides/deploy-mn-app),
[Get faucet tokens](https://docs.midnight.network/guides/acquire-tokens),
[Create a Midnight DApp](https://docs.midnight.network/getting-started/quickstart),
[Bulletin board DApp](https://docs.midnight.network/develop/tutorial/building) (fetched 2026-07-06).

## Networks

| Network | What it is | Faucet |
|---------|------------|--------|
| `undeployed` | Local devnet in Docker (node + indexer + proof server), pre-funded wallets | none needed |
| `preview` | Shared public testnet, pre-release infra | https://midnight-tmnight-preview.nethermind.dev/ |
| `preprod` | Public testnet closest to mainnet | https://midnight-tmnight-preprod.nethermind.dev/ |

Preprod endpoints: indexer `https://indexer.preprod.midnight.network/api/v4/graphql`,
proof server always local at `http://localhost:6300`.

## Token model: tNIGHT → tDUST

Transactions on Preprod are paid in **tDUST**, which is *generated* by holding/delegating
**tNIGHT**:

1. Get your **Unshielded** wallet address (Lace Midnight wallet or the headless CLI wallet).
2. Paste it into the faucet, click **Request tokens** → 1000 tNIGHT in ~2 minutes.
3. **Delegate** the tNIGHT (Lace: "Generate tDUST" button) — tDUST accrues only after the
   delegation transaction confirms on-chain.
4. Wait until the tDUST balance is non-zero before deploying, or you'll hit
   `Wallet.InsufficientFunds`.

Faucet rate limit error: wait a few hours, or ask in the Midnight Discord / Service Desk.

## Deployment path A — hello-world starter repo (docs-recommended)

Using [`example-hello-world`](https://github.com/midnightntwrk/example-hello-world):

```bash
cp .env.preprod.example .env.preprod
# set EXACTLY ONE of (delete the other line):
#   MIDNIGHT_PREPROD_MNEMONIC=word1 ... word24
#   MIDNIGHT_PREPROD_SEED=<64 hex chars>

yarn proof:up          # separate terminal: starts proof server container
yarn test:preprod      # builds wallet, syncs, deploys, calls storeMessage
```

Success ends with the line you need for the certificate:

```text
INFO: Contract deployed at: bba6579743ae23b44301d4a9f8df30dbd5244d63a59d8fbc2c9fc7ea521a04f8
```

Notes:

- First wallet sync on Preprod can be slow (60-min default timeout; raise with
  `MIDNIGHT_SYNC_TIMEOUT_MS=7200000 yarn test:preprod`).
- Deployment takes ~20–30 seconds once funded.
- `.env.preprod` contains your wallet secret — it is gitignored; never commit it.
- Preview works the same: `.env.preview` + `yarn test:preview`.

## Deployment path B — create-mn-app scaffold

```bash
npx create-mn-app my-app          # choose Contract → hello-world
npm run setup -- --network preprod   # or: preview
```

First run against a public network generates a wallet and prints the faucet URL. The
contract address and network are stored in `.midnight-state.json` (gitignored). Network
choice is sticky; switch with `npm run network <name>`. Then `npm run cli` to interact.

## Deployment path C — example-bboard CLI (interactive)

`npm run preprod-remote` in `bboard-cli` walks through wallet creation, faucet funding,
and deploy/join menus interactively. Good for understanding the moving pieces.

## Verify on a block explorer (screenshot this)

Look up the contract address on:

- https://preprod.midnightexplorer.com/
- https://midnight-preprod.subscan.io/

The explorer shows the deploy transaction and subsequent call transactions.

## Shut down

```bash
yarn proof:down    # or stop the docker container
```
