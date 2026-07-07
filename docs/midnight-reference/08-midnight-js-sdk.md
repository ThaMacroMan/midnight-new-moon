# 08 — Midnight.js SDK (Providers, Deploy, Interact)

Source: [How to configure providers](https://docs.midnight.network/guides/configure-providers)
(fetched 2026-07-06). Midnight.js API reference v4.0.4.

## Package landscape

| Package | Purpose |
|---------|---------|
| `@midnight-ntwrk/midnight-js-types` | `MidnightProviders`, `WalletProvider`, `MidnightProvider` types |
| `@midnight-ntwrk/midnight-js-contracts` | `deployContract`, `findDeployedContract` |
| `@midnight-ntwrk/midnight-js-network-id` | `setNetworkId('preprod')` |
| `@midnight-ntwrk/midnight-js-level-private-state-provider` | Encrypted local private-state storage |
| `@midnight-ntwrk/midnight-js-indexer-public-data-provider` | Query/subscribe to on-chain state via GraphQL |
| `@midnight-ntwrk/midnight-js-node-zk-config-provider` | Load keys/zkir from `managed/` on disk |
| `@midnight-ntwrk/midnight-js-fetch-zk-config-provider` | Load ZK artifacts over HTTP (browser) |
| `@midnight-ntwrk/midnight-js-http-client-proof-provider` | Talk to the local proof server |
| `@midnight-ntwrk/ledger-v8` | Ledger types (`ZswapSecretKeys`, `DustSecretKey`, ...) |
| `@midnight-ntwrk/wallet-sdk-facade` | Headless wallet (`WalletFacade`) for Node CLIs |

## Setup order

1. **Set the network ID first** — all packages read it:

```typescript
import { setNetworkId } from '@midnight-ntwrk/midnight-js-network-id';
setNetworkId('preprod');   // 'mainnet' | 'preview' | 'preprod' | 'undeployed'
```

2. In Node.js, polyfill WebSocket for indexer subscriptions:

```typescript
import { WebSocket } from 'ws';
globalThis.WebSocket = WebSocket as unknown as typeof globalThis.WebSocket;
```

## The five providers

```typescript
import { type MidnightProviders } from '@midnight-ntwrk/midnight-js-types';
import { levelPrivateStateProvider } from '@midnight-ntwrk/midnight-js-level-private-state-provider';
import { indexerPublicDataProvider } from '@midnight-ntwrk/midnight-js-indexer-public-data-provider';
import { httpClientProofProvider } from '@midnight-ntwrk/midnight-js-http-client-proof-provider';
import { NodeZkConfigProvider } from '@midnight-ntwrk/midnight-js-node-zk-config-provider';

const zkConfigProvider = new NodeZkConfigProvider<MyCircuitKeys>(
  '/path/to/contract/managed/my-contract',   // dir containing keys/ and zkir/
);

const providers: MyProviders = {
  privateStateProvider: levelPrivateStateProvider<PrivateStateId, MyPrivateState>({
    privateStateStoreName: 'my-contract-private-state',
    signingKeyStoreName: 'my-contract-private-state-signing-keys',
    privateStoragePasswordProvider: () => 'your-encryption-password',  // derive from wallet creds in prod
  }),
  publicDataProvider: indexerPublicDataProvider(
    'https://indexer.preprod.midnight.network/api/v4/graphql',
    'wss://indexer.preprod.midnight.network/api/v4/graphql/ws',
  ),
  zkConfigProvider,
  proofProvider: httpClientProofProvider('http://localhost:6300', zkConfigProvider),
  walletProvider,          // implements getCoinPublicKey, getEncryptionPublicKey, balanceTx
  midnightProvider: walletProvider,  // same object can implement submitTx
};
```

Local devnet indexer: `http://localhost:8088/api/v4/graphql` (+ `ws://.../ws`).

`MidnightProviders<CircuitKeys, PrivateStateId, PrivateState>` is generic over the union of
your circuit names, your private-state storage key literal, and the private-state shape.
Keep those aliases in a shared `common-types.ts`.

## Wallet provider (Node CLI)

Implement `WalletProvider` + `MidnightProvider` over the Wallet SDK `WalletFacade`, with
`ZswapSecretKeys`/`DustSecretKey` derived from the wallet seed. Key method:

```typescript
async balanceTx(tx: UnboundTransaction, ttl: Date = ttlOneHour()): Promise<FinalizedTransaction> {
  const recipe = await this.wallet.balanceUnboundTransaction(
    tx,
    { shieldedSecretKeys: this.zswapSecretKeys, dustSecretKey: this.dustSecretKey },
    { ttl },
  );
  return await this.wallet.finalizeRecipe(recipe);
}

submitTx(tx: FinalizedTransaction): Promise<string> {
  return this.wallet.submitTransaction(tx);
}
```

## Deploy and connect

```typescript
import { deployContract, findDeployedContract } from '@midnight-ntwrk/midnight-js-contracts';

const deployed = await deployContract(providers, {
  compiledContract: CompiledMyContract,
  privateStateId: myPrivateStateKey,
  initialPrivateState: myInitialPrivateState,
});
// contract address: deployed.deployTxData.public.contractAddress

const found = await findDeployedContract(providers, {
  contractAddress,
  compiledContract: CompiledMyContract,
  privateStateId: myPrivateStateKey,
  initialPrivateState: myInitialPrivateState,
});
```

Call circuits on a deployed contract via `deployed.callTx.<circuitName>(...args)`; await
`tx.wait()` for the receipt (`status === 'APPLIED_TO_CHAIN'`).

## Browser DApps (Lace wallet)

Browser DApps connect through the DApp connector at `window.midnight.mnLace`:
`await window.midnight.mnLace.enable()` returns an API with `getUsedAddresses()`,
`signTx()`, `submitTx()`, etc. The Lace extension must be set to the same network and to
the local proof server. (See the leaderboard tutorial for a full browser flow.)
