# Starship-Specific Notes

Running reference of this project's architecture/patterns, accumulated across sessions.

## Entry point & crate structure

- Binary entry point: `fn main()` at `src/main.rs:168`.
- The project is a lib+bin split:
  - `src/lib.rs` defines the `starship` **library crate** — all real logic lives here
    (`context`, `module`, `print`, `configure`, etc.).
  - `src/main.rs` is a thin **binary crate** that just does `use starship::{...}` and
    wires CLI parsing to library calls.
  - `lib.rs:10` comment: "Lib is present to allow for benchmarking" — benchmarks link
    the lib directly, skipping the CLI layer.
- Neither `main.rs` nor `lib.rs` appear in `Cargo.toml` — Cargo auto-detects these by
  filename convention. Contrast with `build.rs`, which requires an explicit
  `build = "build.rs"` key (`Cargo.toml:5`) since build scripts are opt-in, not a
  filename convention Cargo scans for.

## Startup sequence (`main.rs:168-215`)

1. `logger::init()` — set up logging.
2. `init_global_threadpool()` (`main.rs:319`) — builds the global `rayon` thread pool
   sized via `num_rayon_threads()` (`lib.rs:36`, respects `STARSHIP_NUM_THREADS` env
   var, else caps at 8 logical cores). Worth revisiting once we read `print.rs` —
   this is presumably where module rendering gets parallelized.
3. `rayon::spawn(...)` to delete old log files in the background.
4. `Cli::try_parse()` — clap derive-based arg parsing (see rust-concepts.md).
5. `match args.command { ... }` (`main.rs:216`) dispatches to the `Commands` enum
   variants defined at `main.rs:67-166`.
6. For the actual shell prompt: `Commands::Prompt` (`main.rs:227-240`) calls
   `print::prompt(properties, target)` — this is the real entry into the module
   system (segment.rs / module.rs / modules/*.rs). Next to read per the agreed
   reading order.

## `build.rs` — compile-time codegen (`build.rs`)

`build.rs` compiles into its *own* separate throwaway executable, run once by Cargo
*before* the real `starship` crate compiles. Its own binary is discarded; only the
files it writes to `OUT_DIR` (plus `cargo:...` directives it prints to stdout) carry
forward into the real build. Two things it generates here:

1. **Version metadata** via `shadow_rs` (`build.rs:8`) — bakes in git/version info
   at compile time (can't be read at runtime; the binary may run on a machine with
   no `.git`). Pulled into the crate via the `shadow!(shadow)` macro at `lib.rs:8`,
   which expands to an `include!` of the generated file. This is where
   `shadow::PKG_VERSION` / `shadow::CLAP_LONG_VERSION` (used in `main.rs:18-19` for
   clap's `#[clap(version=...)]`) come from.
2. **Embedded presets** via `gen_presets_hook` (`build.rs:23-63`) — reads every file
   in `docs/public/presets/toml/` at compile time and generates `get_preset_list()` /
   `get_preset_content()` functions that `include_str!` each preset's contents
   directly into the binary. Called at runtime from `print.rs:522` and
   `print.rs:536` as `shadow::get_preset_list()` / `shadow::get_preset_content()`
   (they land in the `shadow` module because the hook's generated text gets
   appended into shadow_rs's generated output).
3. (Windows only) embeds the `.exe` icon/manifest as a compiled-in resource via
   `winres` (`build.rs:12-18`).

Net effect: none of this filesystem/git reading happens at runtime — it's all
frozen into the binary at compile time, so the shipped executable has zero runtime
dependency on `docs/public/presets/` or a `.git` directory existing.

## Reading order (agreed)

1. `src/segment.rs` — smallest core type
2. `src/module.rs` — how a prompt module is structured
3. One simple module in `src/modules/` (e.g. `directory.rs`, `character.rs`) —
   avoid `git_status.rs` first
4. `src/print.rs` — the orchestrator, read last
5. `src/configs/` — serde-derive config pattern used by every module
