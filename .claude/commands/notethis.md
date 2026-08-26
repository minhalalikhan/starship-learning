---
description: Capture this session's learning into _NOTES/, split into Rust concepts and Starship-specific points
argument-hint: [optional: specific topic or focus to emphasize]
---

Review this conversation and update my learning notes in `_NOTES/`.

Focus (if given): $ARGUMENTS

Rules:
- Split content across exactly two files:
  - `_NOTES/rust-concepts.md` — general Rust language/ecosystem concepts (ownership,
    traits, derive macros, build scripts, cargo conventions, etc.), written so they
    generalize beyond this codebase. Where a concept showed up in starship, add a
    pointer back (`file.rs:line`), but the explanation itself should stand alone.
  - `_NOTES/starship-specifics.md` — this project's architecture, patterns, and
    conventions (module system, config loading, crate layout, CLI dispatch, etc.).
- These are **running references, not session logs**. Update additively:
  - If a topic already has a section, extend/refine it in place — don't duplicate.
  - If a topic is new, add a new section in a sensible place (not just appended at
    the end).
  - Don't timestamp entries or write "in this session we discussed..." framing —
    write as accumulated reference material, like a personal wiki.
- Be concrete: cite exact `file.rs:line` locations for anything tied to code we
  looked at, and link the relevant Rust Book / std docs chapter when one applies
  (matching the citation style already used in both files).
- Keep it to what was actually non-obvious or newly learned this session — don't
  restate things already well-covered in the existing notes.
- If both files already exist, read them first so you don't restructure or
  contradict what's already there.
- After updating, give me a short summary (a few bullet points) of what was
  added or changed, not the full file contents.
