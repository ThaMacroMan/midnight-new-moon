# 02 — Compact Language (v0.23, compiler 0.31.x)

Sources: [Writing a contract](https://docs.midnight.network/compact/reference/writing),
[Hello World](https://docs.midnight.network/getting-started/hello-world),
`user-midnight` MCP `midnight-get-latest-syntax` (fetched 2026-07-06).

> Compact looks like TypeScript but is NOT TypeScript. Syntax changes between versions —
> always verify against this file and `midnight-get-latest-syntax` before writing code.

## Minimal contract (compiles on current toolchain)

From the official hello-world template:

```compact
pragma language_version >= 0.23;

import CompactStandardLibrary;

export ledger message: Opaque<"string">;

export circuit storeMessage(customMessage: Opaque<"string">): [] {
    message = disclose(customMessage);
}
```

Docs also use the exact-version form `pragma language_version 0.23;` (bboard) and bounded
ranges like `pragma language_version >= 0.16 && <= 0.23;`. Do NOT use patch versions
(`0.23.0`) or chained comparisons without `&&`.

## Program structure

1. `pragma language_version ...;`
2. `import CompactStandardLibrary;` (built into the compiler, always import it)
3. Type declarations (`export enum`, `export struct`)
4. Ledger declarations (`export ledger name: Type;` — individual lines, NOT a `ledger { }` block)
5. Optional `constructor(...) { ... }` (initializes ledger fields at deploy time)
6. `witness` declarations (signatures only — implementations live in TypeScript)
7. `circuit` definitions (the on-chain entry points)

## Types

| Type | Notes |
|------|-------|
| `Field` | Unbounded finite-field element |
| `Boolean` | true/false |
| `Bytes<N>` | Fixed-size byte array, e.g. `Bytes<32>` |
| `Uint<N>` / `Uint<0..MAX>` | Same family: `Uint<8>` ≡ `Uint<0..255>`. Max width 248 bits |
| `Counter` | Ledger ADT: `.increment(n)`, `.decrement(n)`, `.read()`, `.lessThan(n)`, `.resetToDefault()` |
| `Map<K, V>` | `.insert`, `.lookup`, `.member`, `.remove`, `.isEmpty`, `.size` — all usable in circuits |
| `Set<T>` | `.insert`, `.remove`, `.member`, `.isEmpty`, `.size` |
| `Vector<N, T>` | Fixed-size array |
| `List<T>` | Dynamic list |
| `Maybe<T>` | `some<T>(v)` / `none<T>()`, check `.is_some`, read `.value` |
| `Either<L, R>` | `left<L,R>(v)` / `right<L,R>(v)`, check `.is_left` |
| `Opaque<"string">` / `Opaque<"Uint8Array">` | Only these two tags. Opaque to circuits (hashed), plain string/Uint8Array in TS |

Arithmetic: `+`, `-`, `*` only (no documented `/`, `%`, or bitwise ops). Result types
widen (`Uint<64> + Uint<64>` → wide bounded type), so cast back: `(a + b) as Uint<64>`.
Subtraction fails at runtime if the result would be negative.

Casts use `expr as Type` only. `Uint → Bytes` needs two hops: `(amount as Field) as Bytes<32>`.
`Boolean → Field` needs `(flag as Uint<0..1>) as Field`.

## Circuits

```compact
export circuit increment(): [] {            // [] is the "no return" type — Void does not exist
  counter.increment(1);
}

export circuit get(): Uint<64> {            // circuits can return values
  assert(state == State.SET, "Attempted to get uninitialized value");
  return value;
}

pure circuit helper(x: Field): Field {      // "pure circuit", never "pure function"
  return x;
}
```

- `export` makes a circuit a contract entry point callable in transactions.
- Circuits have fixed computational bounds at compile time (no unbounded loops).
- Circuit parameters are private (witness data) by default — see 04-disclose-and-privacy.md.

## Witnesses

Declaration only; the implementation is TypeScript in your DApp:

```compact
witness secretKey(): Bytes<32>;
witness findUser(id: Bytes<32>): Maybe<UserData>;
```

Witness results cannot be trusted by the contract (each user supplies their own
implementation) — validate with `assert` inside circuits.

## Constructor

```compact
export ledger authority: Bytes<32>;
export ledger round: Counter;

constructor(sk: Bytes<32>, v: Uint<64>) {
  authority = disclose(publicKey(round, sk));
  value = disclose(v);
  state = State.SET;
}
```

`sealed ledger` fields can only be set in the constructor.

## Standard library highlights

```compact
circuit transientHash<T>(value: T): Field;                       // NOT safe for ledger storage
circuit transientCommit<T>(value: T, rand: Field): Field;
circuit persistentHash<T>(value: T): Bytes<32>;                  // safe for ledger storage
circuit persistentCommit<T>(value: T, rand: Bytes<32>): Bytes<32>;
```

`pad(N, "prefix")` pads a string literal to `Bytes<N>` — used for domain-separating hashes.

There is NO builtin `public_key()`. Derive an identity commitment by hashing, e.g. from the
official bboard contract:

```compact
export circuit publicKey(sk: Bytes<32>, sequence: Bytes<32>): Bytes<32> {
  return persistentHash<Vector<3, Bytes<32>>>([pad(32, "bboard:pk:"), sequence, sk]);
}
```

## Common mistakes (from the MCP syntax database)

| Wrong | Correct |
|-------|---------|
| `ledger { field: Type; }` block | `export ledger field: Type;` per line |
| `circuit fn(): Void` | `circuit fn(): []` |
| `Cell<Field>` | `Field` (Cell removed in 0.15) |
| `counter.value()` | `counter.read()` |
| `Choice::rock` | `Choice.rock` (dot notation) |
| `witness fn(): T { ... }` | `witness fn(): T;` (no body) |
| `pure function` | `pure circuit` |
| `enum State {...}` without export | `export enum State {...}` (needed for TS access) |
| Module-level `const MAX = 1000;` | `pure circuit max(): Uint<64> { return 1000; }` |
| `let` as identifier | reserved keyword — rename |
| `NativePoint` | `JubjubPoint` (renamed in compiler 0.30.0) |
| `Uint<254>` | max is `Uint<248>` |
| `if (witnessVal == x)` | `if (disclose(witnessVal == x))` |
