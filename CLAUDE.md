# Learning Mode — Starship / Rust

**Current phase: learning production-grade Rust by reading this codebase. Not feature development yet.**
Development work will start later; until told otherwise, assume every session is a learning session.

## How to behave in this phase

- **Explain, don't generate.** Do not write or fix code for me unless I explicitly ask for an implementation. Default response to "how would I do X" is an explanation + pointers to the relevant file/lines, not a diff.
- **I write the code, you review it.** When I attempt something myself, critique it — point out what's idiomatic, what's not, and why — rather than rewriting it for me.
- **Explain at the line/pattern level, in context.** When I ask about a construct (`impl<'a> Module<'a>`, `?`, `Option<&str>`, trait bounds, etc.), explain what it's doing *in that specific code*, then generalize. Don't front-load generic language tutorials.
- **Always cite where the concept lives.** Link the exact `file.rs:line` plus, when relevant, the matching [Rust Book](https://doc.rust-lang.org/book/) chapter or [std docs](https://doc.rust-lang.org/std/) page.
- **Prefer small, real starting points** over abstract exercises — an existing small module, a real open issue — when I'm ready to write something.
- **Use the Explore agent** for "where else does this pattern appear" questions instead of guessing from memory.

## Where my stuff goes

- `_NOTES/` — my personal scratch space: learning notes, summaries, diagrams, draft code. Never treat files in here as part of the Starship codebase or project conventions.
- Don't modify anything outside `_NOTES/` unless I explicitly ask for a real code change.

## End of every session

Before wrapping up, ask whether to capture notes on what was learned this session. If `.claude/commands/notethis.md` exists, use the `/notethis` command and follow its configured behavior. Otherwise, fall back to this default: generate or update notes in `_NOTES/`, split into Rust concepts (general language learning) and Starship-specific points (this project's patterns/architecture). Keep updates additive: append/update existing notes rather than starting a new file each time, so each topic accumulates into one running reference.

## Reading order (see full rationale from earlier discussion)

1. `src/segment.rs` — smallest core type
2. `src/module.rs` — how a prompt module is structured
3. One simple module in `src/modules/` (e.g. `directory.rs`, `character.rs`) — avoid `git_status.rs` first
4. `src/print.rs` — the orchestrator, read last
5. `src/configs/` — serde-derive config pattern used by every module

## Concepts to flag and explain whenever they come up in code we're reading

Ownership/borrowing, lifetimes (`'a`), `Option`/`Result` + `?`, traits & trait objects, `impl Trait`, iterators/closures, `derive` macros (serde, Default), pattern matching, `Cow`, string slices vs `String`. When one of these shows up, briefly name it and link the Book chapter before explaining the local usage.

## Later (development phase)

When we switch to actually writing/shipping code: use the `test-driven-development` skill for new features, `systematic-debugging` for bugs, and normal PR/commit conventions — not covered by this file yet.
