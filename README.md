# New Moon 🌑

Level 1 ("New Moon") submission for the **Midnight Monthly Moonshots** certificate program:
a first privacy-preserving smart contract on the [Midnight](https://midnight.network)
blockchain, written in Compact, with public ledger state, a private witness, and deliberate
use of `disclose()`.

## Initial Product Idea (draft — to be refined)

> **Status: DRAFT.** Placeholder concept to edit or replace before submission.

**Quiet Vouch** — a private endorsement board. Members of a community can vouch for a
person or project without revealing who vouched. Each member holds a local secret key
(private witness, never leaving their machine); vouching publishes only a hash commitment
derived from that key plus a round counter, so endorsements are unlinkable across rounds.
The public ledger shows _what_ has been vouched for and _how many_ endorsements it has —
verifiable by anyone — while zero-knowledge proofs guarantee each vouch came from a real,
distinct member who hasn't double-vouched. `disclose()` is used exactly twice: once to
publish the endorsement subject, and once to publish the commitment — the identity itself
is never disclosed. Useful for anonymous professional references, whistleblower-adjacent
endorsements, or DAO reputation without social pressure.

## Public State vs Private Witness

Midnight contracts execute across three contexts: the **public on-chain ledger**,
**zero-knowledge circuits**, and the **user's local machine**.

- **Public ledger state** — every `export ledger` declaration in a Compact contract lives
  on-chain and is readable by anyone via an indexer or block explorer:

  ```compact
  export ledger message: Opaque<"string">;
  export ledger round: Counter;
  ```

- **Private witness** — a `witness` is a function _signature_ declared in Compact but
  _implemented_ in the DApp's local TypeScript. It runs on the user's machine and feeds
  private data (e.g. a secret key) into the ZK proof without ever putting it on-chain:

  ```compact
  witness localSecretKey(): Bytes<32>;
  ```

  The contract can't trust witness output blindly (every user runs their own
  implementation), so circuits enforce correctness with `assert` — e.g. proving the caller
  knows the preimage of a stored hash.

- **`disclose()` — the explicit bridge.** The official docs define the boundary precisely:
  all data that is not a ledger field (or ledger-operation argument/return) is kept
  confidential, and all non-witness computation is enforced to be correct. Anything derived
  from witness data — including circuit parameters, which are private by default — cannot
  be written to the ledger, returned from an exported circuit, or leaked through a
  comparison unless wrapped in `disclose()`. The compiler rejects any undeclared
  disclosure, making privacy the default and every disclosure a deliberate, reviewable
  decision:

  ```compact
  export circuit storeMessage(newMessage: Opaque<"string">): [] {
    message = disclose(newMessage);  // deliberate: the message is meant to be public
  }
  ```

The canonical pattern combining all three: store `persistentHash(secretKey, round)` on the
ledger as an ownership commitment. The secret stays local (witness), the hash is public
(ledger), and the ZK proof lets the owner later prove "I know the preimage" without
revealing it — a signature-like effect built from hashing alone.

## Setup

See [JOSHSSETUP.md](JOSHSSETUP.md) for exact macOS install commands. Short version:

```bash
# 1. Compact toolchain
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/midnightntwrk/compact/releases/latest/download/compact-installer.sh | sh
source ~/.zshrc && compact update

# 2. Node 22 (via nvm) and Docker Desktop (manual install)
nvm install 22

# 3. Proof server (separate terminal, keep running)
docker run -p 6300:6300 midnightntwrk/proof-server:latest midnight-proof-server -v

# 4. Compile the contract (once it exists)
compact compile contracts/<name>.compact contracts/managed/<name>
```

## Project layout

```
New Moon/
├── submissions/             # One folder per Moonshots level (+ idea submission)
│   ├── level-1-new-moon/    # ← active (each level has josh/ and nolan/)
│   ├── level-2-waxing-crescent/
│   ├── level-3-first-quarter/
│   ├── idea-submission/
│   ├── level-4-waxing-gibbous/  # locked
│   ├── level-5-full-moon/       # locked
│   └── level-6-supermoon/       # locked
├── contracts/               # Legacy Level 1 location — prefer submissions/level-1-new-moon/josh/
├── docs/
│   └── midnight-reference/  # Local index of official Midnight docs (see INDEX.md)
├── .agents/skills/          # Agent skills: midnight-compact, midnight-toolchain, midnight-deploy
├── README.md
└── JOSHSSETUP.md
```

## Level 1 "New Moon" submission checklist

- [x] Toolchain installed (compact 0.3.0 / compiler 0.31.1, Node v22.22.1, Docker 29.2.1)
- [ ] First Compact contract with public ledger state + private witness, using `disclose()` deliberately
- [ ] Contract compiles via `compact compile` and generates `managed/` (circuits + keys)
- [ ] Passing test suite
- [ ] Deployed to Preview/Preprod with a visible contract address
- [ ] Contract address verified on a block explorer ([preprod.midnightexplorer.com](https://preprod.midnightexplorer.com/))
- [ ] Screenshot: successful compile output
- [ ] Screenshot: deployed contract address
- [ ] Public GitHub repo with this README (setup + explainer + product idea)
- [ ] Minimum 5 meaningful commits

## Reference

- Local docs index: [docs/midnight-reference/INDEX.md](docs/midnight-reference/INDEX.md)
- Official docs: https://docs.midnight.network (append `.md` to any path for raw markdown)
- Faucets: [Preprod](https://midnight-tmnight-preprod.nethermind.dev/) · [Preview](https://midnight-tmnight-preview.nethermind.dev/)
