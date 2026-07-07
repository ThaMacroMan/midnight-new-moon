# 🌑 Level 1 — New Moon Submission

**Status:** In progress

In the new moon, the sky holds the moon entirely in shadow — present, but unseen. That is
where you begin. You stand up your toolchain, write your first contract in Compact, and
deploy to Preview/Preprod. Nothing is public yet, and nothing needs to be.

**Mission this cycle:** Toolchain set up, first Compact contract written and deployed on
Preview/Preprod, plus an initial idea.

> No prize — this is the entry level. Complete it to unlock the prize track from Level 2
> onward.

## Who can join?

Open to everyone. A good fit if you are curious about building privacy-first applications
on Midnight, have basic frontend or full-stack experience, and enjoy learning by building
real, shipped things.

## What you will learn

- Installing the Midnight toolchain (Compact compiler, proof server, Node 22, Docker)
- Writing a Compact contract with public ledger state and a private witness
- Using `disclose()` deliberately to control what becomes public
- Compiling to ZK circuits and deploying to Preprod

## Requirements to pass

- [ ] Toolchain installed and a contract that compiles via `compact compile`
- [ ] Passing test suite
- [ ] Generated `managed/` directory present (circuits + keys)
- [ ] Contract deployed to Preview or Preprod with a visible contract address
- [ ] An initial product idea (1 short paragraph) drafted in the [root README](../../README.md)
- [ ] Minimum 5 meaningful commits

## Submission checklist

- [ ] Public GitHub repository with a README.md
- [ ] Setup instructions (how to run locally)
- [ ] Screenshot: successful compile output (circuits listed)
- [ ] Screenshot: contract deployed with address shown
- [ ] README section explaining public state vs private witness
- [ ] Initial product idea paragraph
- [ ] Minimum 5 meaningful commits

## This folder

Each person works in their own subfolder:

- `josh/` — Josh's contract source, tests, screenshots, and submission artifacts
- `nolan/` — Nolan's contract source, tests, screenshots, and submission artifacts
