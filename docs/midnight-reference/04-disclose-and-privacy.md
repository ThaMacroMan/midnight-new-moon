# 04 — disclose() and Explicit Disclosure

Source: [Explicit disclosure in Compact: The Midnight "Witness Protection Program"](https://docs.midnight.network/compact/reference/explicit-disclosure)
(fetched 2026-07-06).

## The rule

A Compact program must **explicitly declare** its intention to disclose data that might be
private before:

1. storing it in the public ledger,
2. returning it from an exported circuit, or
3. passing it to another contract.

Privacy is the default; disclosure is an explicit exception. "Witness data" is anything
returned by a witness, any exported-circuit argument, any constructor argument — and
**anything derived from those values**.

## Basic usage

```compact
import CompactStandardLibrary;

witness getBalance(): Bytes<32>;

export ledger balance: Bytes<32>;

export circuit recordBalance(): [] {
  balance = disclose(getBalance());
}
```

Without `disclose()`, the compiler rejects the program:

```text
Exception: line 6 char 11:
  potential witness-value disclosure must be declared but is not:
    witness value potentially disclosed:
      the return value of witness getBalance at line 2 char 1
    nature of the disclosure:
      ledger operation might disclose the witness value
```

`disclose()` itself does nothing at runtime — it only tells the compiler this disclosure
is intentional.

## The compiler tracks derived values

Passing witness data through arithmetic, casts, struct fields, or helper circuits does not
hide it. The compiler's abstract interpreter follows the data along every path and reports
the full chain in the error message. You can place `disclose()` anywhere along the path,
but **best practice is to put it as close to the disclosure point as possible**, and for
structured values, wrap only the portions that actually contain witness data.

## Conditionals and return values disclose too

Even a comparison result leaks information about the witness:

```compact
witness getBalance(): Uint<64>;

export circuit balanceExceeds(n: Uint<64>): Boolean {
  return getBalance() > n;          // ❌ compiler error: comparison involving witness value
}
```

Fix: `return disclose(getBalance() > n);` — you are deliberately revealing one bit.
Likewise, branching needs `if (disclose(witnessVal == expected)) { ... }`.

## Circuit parameters are witness data

From the hello-world tutorial: *"Circuit parameters are always private by default."*

```compact
export circuit storeMessage(newMessage: Opaque<"string">): [] {
  message = disclose(newMessage);   // required even for a plain parameter
}
```

## Safe standard-library routines

The compiler treats some stdlib routines as sufficiently disguising:

- `transientCommit(e)` — treated as NOT containing witness data (no disclose needed)
- `transientHash(e)` — still treated as witness data (disclose required)
- In practice `persistentHash`/`persistentCommit` results are what you store on-chain;
  contracts in the official docs still wrap those stores in `disclose()` (see bboard's
  `owner = disclose(publicKey(...))`).

## Design checklist for the Level 1 contract

- [ ] Every ledger write of witness-derived data wrapped in `disclose()` — deliberately
- [ ] Comment each `disclose()` with WHAT is being revealed and WHY that's acceptable
- [ ] Raw secrets never disclosed — only hashes/commitments of them
- [ ] Comparisons on witness values wrapped: `assert(disclose(a == b), "...")`
