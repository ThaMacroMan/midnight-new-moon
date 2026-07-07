# 03 — Public Ledger State vs Private Witnesses

Sources: [Writing a contract](https://docs.midnight.network/compact/reference/writing),
[Bulletin board DApp](https://docs.midnight.network/develop/tutorial/building) (fetched 2026-07-06).

## The three execution contexts

A Compact contract executes across three contexts:

1. **On-chain ledger** — public, persistent state visible to everyone.
2. **Zero-knowledge circuits** — proven computation; correctness is enforced without
   revealing inputs.
3. **The user's local machine** — the DApp, which supplies private data via witnesses.

## Ledger: the public side

Every `ledger` declaration is on-chain state:

```compact
export ledger state: State;                       // enum, public
export ledger message: Maybe<Opaque<'string'>>;   // public message or none
export ledger sequence: Counter;                  // replay protection
export ledger owner: Bytes<32>;                   // a hash commitment, not an identity
```

Anyone can read these values through an indexer or explorer. Assignments write directly
(`state = State.VACANT;`); ADTs like `Counter`/`Map`/`Set` use operations
(`sequence.increment(1);`).

## Witnesses: the private side

A `witness` is a callback into the DApp's local TypeScript, declared in Compact with a
signature only:

```compact
witness localSecretKey(): Bytes<32>;
```

Key properties (from the official docs):

- Witness code runs **locally**, never on-chain. Its return value is private input to the proof.
- Each user could run a *different* implementation, so the contract **cannot trust**
  witness results — enforce correctness with `assert` inside circuits.
- The name "witness" comes from ZK literature: the evidence you need to believe a statement.

## The confidentiality rule (verbatim from docs)

> - all data that is not a ledger field and is not an argument or return value of a ledger
>   operation is kept confidential
> - all computation that is not done in a `witness` function is enforced to be correct.

## The canonical pattern: hash-commitment identity

From the bulletin board contract — prove ownership without revealing identity:

```compact
witness localSecretKey(): Bytes<32>;

export circuit publicKey(sk: Bytes<32>, sequence: Bytes<32>): Bytes<32> {
  return persistentHash<Vector<3, Bytes<32>>>([pad(32, "bboard:pk:"), sequence, sk]);
}

export circuit post(newMessage: Opaque<'string'>): [] {
  assert(state == State.VACANT, "Attempted to post to an occupied board");
  owner = disclose(publicKey(localSecretKey(), sequence as Field as Bytes<32>));
  message = disclose(some<Opaque<'string'>>(newMessage));
  state = State.OCCUPIED;
}

export circuit takeDown(): Opaque<'string'> {
  assert(state == State.OCCUPIED, "Attempted to take down post from an empty board");
  assert(owner == publicKey(localSecretKey(), sequence as Field as Bytes<32>),
         "Attempted to take down post, but not the current owner");
  const formerMsg = message.value;
  state = State.VACANT;
  sequence.increment(1);
  message = none<Opaque<'string'>>();
  return formerMsg;
}
```

- The secret key stays local (witness). Only its **hash** goes on-chain (`owner`).
- `takeDown` proves the caller knows the preimage — a signature-like effect from ZK, using
  only hash preimage resistance.
- The `sequence` counter is mixed into the hash so successive posts by the same user are
  **unlinkable** (and replays are prevented).

## Commitment schemes

Hash data together with a random nonce (`persistentCommit(value, rand)`) and store the
result in the ledger without revealing the data. Later, "open" the commitment by revealing
value+nonce, or `assert` knowledge of them in a circuit without revealing. Never reuse a
nonce — equal nonce+value pairs produce linkable commitments.

## Where private state lives in a DApp

The TypeScript side keeps a private state object (e.g. `{ secretKey: Uint8Array }`) that
witness implementations read from. Midnight.js persists it locally with
`levelPrivateStateProvider` (AES-256-GCM encrypted LevelDB) — see 08-midnight-js-sdk.md.
