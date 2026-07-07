---
name: midnight-compact
description: Write Compact smart contracts for Midnight — ledger declarations, circuits, witnesses, disclose(), types, and current syntax. Use whenever writing, editing, or reviewing .compact files or discussing Compact language features, public/private state, or ZK circuits.
---

# Writing Compact Contracts

Compact looks like TypeScript but is NOT TypeScript, and its syntax changes between
versions. **Never write Compact from memory.**

## Before writing any Compact code

1. Read `docs/midnight-reference/02-compact-language.md` (syntax + common mistakes table).
2. If anything is ambiguous, call the `user-midnight` MCP tool `midnight-get-latest-syntax`
   (authoritative reference with a `commonMistakes` wrong→correct list) and
   `midnight-get-version-info` with repo `compact` for breaking changes.
3. For privacy semantics, read `docs/midnight-reference/03-ledger-and-witnesses.md` and
   `docs/midnight-reference/04-disclose-and-privacy.md`.

Current versions (verify if much time has passed): language 0.23, compiler 0.31.x.

## Contract skeleton

```compact
pragma language_version >= 0.23;

import CompactStandardLibrary;

export ledger message: Opaque<"string">;   // public on-chain state, one per line
export ledger round: Counter;

witness localSecretKey(): Bytes<32>;       // signature only — implementation is TypeScript

export circuit storeMessage(newMessage: Opaque<"string">): [] {
  message = disclose(newMessage);          // params are private by default; disclose deliberately
}
```

## Hard rules (compile errors otherwise)

- Ledger: `export ledger field: Type;` per line — never a `ledger { }` block.
- No-return circuits return `[]`, never `Void`.
- Witnesses have no body: `witness fn(): T;`.
- Helper functions are `pure circuit`, never `function`.
- Enums: `export enum State { A, B }`, accessed as `State.A` (dot, not `::`).
- No module-level `const` — wrap constants in a `pure circuit`.
- Counter reads use `.read()`, not `.value()`.
- Arithmetic widens: cast back with `(a + b) as Uint<64>`. Uint→Bytes needs
  `(x as Field) as Bytes<32>`. Max `Uint<248>`.
- Any witness-derived value written to the ledger, returned from an exported circuit, or
  used in a branch/comparison result must be wrapped in `disclose()` — put it as close to
  the disclosure point as possible and comment what is being revealed and why.
- Identity: there is no `public_key()` builtin. Use the hash-commitment pattern:
  `persistentHash<Vector<3, Bytes<32>>>([pad(32, "app:pk:"), roundBytes, sk])`, mixing in a
  round/sequence counter for unlinkability.

## After writing

Compile immediately and fix errors before proceeding:

```bash
compact compile contracts/<name>.compact contracts/managed/<name>
```

Expected success output: `Compiling N circuits:` with `circuit "<name>" (k=…, rows=…)` lines.
For error decoding, see the commonErrors section of `midnight-get-latest-syntax` output and
https://docs.midnight.network/troubleshoot/compiler-errors.md
