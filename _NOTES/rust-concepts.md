# Rust Concepts — General Learning Notes

Running reference of general Rust language/ecosystem concepts, with pointers back
to where they showed up in the starship codebase.

## Binary vs. library crates (Cargo conventions)

- A package can produce a **library crate** (`src/lib.rs`) and/or a **binary
  crate** (`src/main.rs`) — Cargo detects both by filename convention, no
  `Cargo.toml` entry needed. Extra/renamed binaries need an explicit `[[bin]]`
  table; this project doesn't have one.
- A common pattern (used in starship, `src/lib.rs` + `src/main.rs`): put all real
  logic in the lib crate, keep the bin crate as a thin CLI wrapper (`use` the lib,
  parse args, dispatch). Benefits: the lib can be unit-tested and benchmarked
  directly without going through argument parsing / process boundaries.
- Book ref: [Ch 7.1 — Packages and Crates](https://doc.rust-lang.org/book/ch07-01-packages-and-crates.html)

## Build scripts (`build.rs`)

- Opt-in via `build = "build.rs"` in `Cargo.toml` (default: no build script at
  all) — unlike `main.rs`/`lib.rs`, this is *not* an automatic filename
  convention.
- A build script is compiled and run as its **own separate program**, once,
  *before* Cargo compiles the real crate. Its own compiled executable is
  discarded after running — it isn't part of, or embedded in, the final binary.
- What *does* carry forward:
  - Files it writes into `OUT_DIR` (a Cargo-provided scratch directory), which
    the real crate can pull in at compile time via `include!` /
    `include_str!` / macros that expand to those.
  - Lines it prints to stdout starting with `cargo:` — these are directives to
    Cargo itself (e.g. `cargo:rerun-if-changed=<path>` to control when the
    script reruns, `cargo:rustc-link-lib=...` for linking native libs).
- Typical uses: generating code from external data (schemas, config files),
  embedding version/git metadata, compiling C/C++ dependencies, linking system
  libraries, platform-specific resource embedding (e.g. Windows `.exe` icons).
- Mental model: it's a *code generator that runs before compilation*, not
  something that ends up in the shipped binary itself — only its *output* does.
- Docs ref: [Cargo Book — Build Scripts](https://doc.rust-lang.org/cargo/reference/build-scripts.html)

## `derive` macros

- `#[derive(Parser)]` / `#[derive(Subcommand)]` (clap) generate all the CLI
  parsing boilerplate (arg definitions, help text, subcommand dispatch struct)
  from a plain struct/enum definition — seen on the `Cli` struct and `Commands`
  enum in `src/main.rs:15-27` and `src/main.rs:66-166`.
- General pattern: a derive macro reads the struct/enum's shape (fields, types,
  attributes like `#[clap(...)]`) at compile time and generates an `impl` block
  implementing some trait (here, `clap::Parser`/`clap::Subcommand`) — this is
  the same mechanism as `#[derive(Debug)]` or `#[derive(Serialize)]`, just from
  a third-party crate rather than std.
- Book ref: [Appendix D — Derivable Traits](https://doc.rust-lang.org/book/appendix-03-derivable-traits.html)
  (covers std derives; clap's derive macros follow the same underlying concept —
  proc-macros, not covered in the Book itself)

## Global thread pools (`rayon`)

- `rayon::ThreadPoolBuilder::new().build_global()` (`src/main.rs:319-323`) sets a
  process-wide default thread pool once at startup, sized by
  `num_rayon_threads()` (`src/lib.rs:36`). Later `rayon::spawn(...)` /
  parallel-iterator calls elsewhere in the codebase use this pool implicitly.
  Revisit once `print.rs` is read — likely where modules are rendered in
  parallel.
