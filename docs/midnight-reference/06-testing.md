# 06 — Testing Compact Contracts

Source: [Test and debug](https://docs.midnight.network/compact/test-and-debug) (fetched 2026-07-06).

## Testing layers

| Layer | What it validates |
|-------|-------------------|
| Circuit logic (unit) | Individual circuits produce correct outputs and state transitions |
| Privacy verification | Private data does not leak through public outputs |
| Authorization (negative) | Access control rejects unauthorized operations |
| Integration | Full transaction flows on local devnet / Preview / Preprod |
| Performance | Proof generation completes in acceptable time |

## Unit testing circuits (no blockchain needed)

The compiled `managed/<name>/contract/index.js` exposes a `Contract` class whose
`impureCircuits` can be called directly with a context `{ privateState, ledgerState }`:

```typescript
import { describe, it, expect } from '@jest/globals';
import { Contract } from '../managed/counter/contract/index.js';
import { witnesses, type CounterPrivateState } from '../witnesses.js';

describe('Counter circuit', () => {
  it('should increment counter value', async () => {
    const contract = new Contract(witnesses);
    const privateState: CounterPrivateState = { privateCounter: 0 };

    const context = { privateState, ledgerState: { round: 0n } };
    const result = contract.impureCircuits.increment(context);

    expect(result.newLedgerState.round).toBe(1n);
  });
});
```

Results expose `newLedgerState` and `newContext` (chain calls by passing
`result.newContext` to the next circuit call). Ledger numbers are `bigint` (`0n`, `1n`).
The hello-world starter uses vitest (`yarn test:local` runs `src/test/hw.test.ts`); the docs
examples use jest — either runner works with the same pattern.

## Privacy verification test (the Level 1 requirement in test form)

```typescript
it('should only disclose explicitly disclosed values', async () => {
  const contract = new Contract(witnesses);
  const secretKey = new Uint8Array(32);
  crypto.getRandomValues(secretKey);
  const privateState: BBoardPrivateState = { secretKey };

  const context = { privateState, ledgerState: /* ...vacant board... */ };

  const result = contract.impureCircuits.post(context, 'Message');

  // Owner field contains the disclosed hash commitment, NOT the secret key
  expect(result.newLedgerState.owner).not.toEqual(secretKey);
  // Message was deliberately disclosed
  expect(result.newLedgerState.message.value).toBe('Message');
  // Secret stays in private state
  expect(result.newContext.privateState.secretKey).toEqual(secretKey);
});
```

## Negative tests

Assert that circuits throw on failed `assert` conditions:

```typescript
expect(() => {
  contract.impureCircuits.takeDown(vacantContext);
}).toThrow('Board is vacant');
```

Also test authorization (call with a different secret key → expect throw) and replay
protection (sequence counter increments after each cycle).

## Integration tests (against a network)

```typescript
const tx = await deployedContract.callTx.increment();
const receipt = await tx.wait();
expect(receipt.status).toBe('APPLIED_TO_CHAIN');

const contractState = await providers.publicDataProvider.contractStateObservable(
  deployedContract.deployTxData.public.contractAddress,
  { type: 'latest' }
).toPromise();
expect(contractState.data.round).toBeGreaterThan(0n);
```

## Debug checklist (from the docs)

- **Circuit fails**: check witness return types match declarations, log values feeding
  `assert`s, ensure variables initialized, check `Uint<N>` bounds.
- **Proof generation fails/times out**: circuit too complex, unbounded loops, witness data
  size/range mismatches, memory limits.
- **State doesn't update**: `await tx.wait()` before querying; witness functions must
  return consistent values; use the right ledger operation for the field type.
- Use `pino` logging around transactions to trace `txId`, `blockHeight`, `status`.
