# 05 — Compilation, Circuits, and the managed/ Output

Sources: [Compact compiler usage](https://docs.midnight.network/compact/compilation-and-tooling/compiler-usage),
[Hello World](https://docs.midnight.network/getting-started/hello-world),
[Bulletin board DApp](https://docs.midnight.network/develop/tutorial/building) (fetched 2026-07-06).

## The command

The compiler (`compactc`) is normally invoked through the `compact` dev tool:

```bash
compact compile <source.compact> <target-dir>

# examples from the official docs:
compact compile hello-world.compact managed/hello-world
compact compile src/bboard.compact src/managed/bboard
```

Expected output looks like:

```text
Compiling 1 circuits:
  circuit "storeMessage" (k=6, rows=26)
```

(`k` and `rows` describe the ZK circuit size — bigger circuits mean slower proving.)

## What compilation does

1. Parses and validates the Compact code (including the disclosure checker).
2. Generates zero-knowledge circuits from your logic.
3. Creates proving and verifying keys for each exported circuit.
4. Generates a TypeScript API and JavaScript implementation for DApps.

## The managed/ directory

```text
contracts/
├── managed/
│   └── hello-world/
│        ├── compiler/    # compiler JSON output (contract structure for other tools)
│        ├── contract/    # index.d.ts, index.js, index.js.map — the TS/JS API
│        ├── keys/        # <circuit>.prover and <circuit>.verifier key pairs
│        └── zkir/        # <circuit>.zkir — ZK intermediate representation
└── hello-world.compact
```

Per the compactc man page, for each **exported** circuit the compiler emits one
`zkir/<name>.zkir` file plus `keys/<name>.prover` and `keys/<name>.verifier`. Non-exported
circuits are inlined and produce no artifacts of their own.

## Useful flags

| Flag | Effect |
|------|--------|
| `--skip-zk` | Skip proving-key generation (fast; good while iterating on TS output) |
| `--version` / `--language-version` / `--runtime-version` / `--ledger-version` | Print versions |
| `--no-communications-commitment` | Omit contract-to-contract data-integrity commitment |
| `--compact-path <dirs>` | Where to resolve `include`/`import` files (else `COMPACT_PATH` env var) |

## Other toolchain commands

```bash
compact update             # update compiler to latest
compact compile --version  # show compiler version (0.31.1 as of 2026-06)
```

Formatter (`format-compact`) and fixup (`fixup-compact`) tools also exist — see
`/compact/compilation-and-tooling/` on the docs site.

## Should managed/ be gitignored?

The `keys/` and `zkir/` artifacts are large, binary, and fully reproducible from source with
`compact compile`. Official example repos treat `managed/` as build output. Recommended:
gitignore `**/managed/` and document the compile command in the README. (For the Level 1
certificate, the *screenshot* of successful compile output is the evidence, not committed keys.)
