# AGENTS.md

Aidoku community sources: Rust crates compiled to WASM for the Aidoku app. See `CONTRIBUTING.md` for review expectations and the [official aidoku-rs book](https://aidoku.github.io/aidoku-rs/book/) for the source API.

## Layout

- `sources/<lang>.<id>/` — one source per directory. Each is a **standalone cargo crate** (no root `Cargo.toml`, no workspace).
- `templates/<name>/` — shared template crates that sources depend on via `path = "../../templates/<name>"`. Templates expose a `Params` struct + `Impl` trait; a source's `lib.rs` is often just a few lines wiring `params()` into `register_source!(...)`.
- `public/` — generated site (build output + site assets), deployed to gh-pages. Not hand-edited except `index.html`/`main.js`/`styles.css`.
- `res/` inside each source — `source.json` (metadata), `filters.json`, `settings.json`.

## Build / verify (per source, run inside `sources/<id>/`)

- Requires `aidoku-cli` and the `wasm32-unknown-unknown` target:
  `cargo install --git https://github.com/Aidoku/aidoku-rs.git aidoku-cli` and `rustup target add wasm32-unknown-unknown`.
- `aidoku package` — build the `.aix` package (this is what CI does; plain `cargo build` does not produce a usable package).
- `aidoku verify sources/*/package.aix` — validate built packages.
- `cargo test` — run in-source `#[cfg(test)]`/`#[aidoku_test]` tests; `.cargo/config.toml` already sets the wasm runner (`aidoku-test-runner`).
- `cargo fmt` and `cargo clippy` — run per source; CI fails on any clippy warning, so builds must be warning-free.
- CI (`pr.yaml`, `clippy.yaml`) only lints/builds **changed** directories, extracted from the PR diff (first two path segments under `sources/` or `templates/`).

## Source conventions

- `#![no_std]`, `crate-type = ["cdylib"]`, edition 2024, release profile with `panic = "abort"`, `opt-level = "s"`, `strip = true`, `lto = true`.
- `rustfmt.toml` sets **hard tabs** — `cargo fmt` output uses tabs, not spaces.
- `res/*.json` must use **tab indentation** and every file needs a trailing newline.
- Bump `info.version` in `source.json` when a source's behavior changes.
- Single-threaded runtime: use `RefCell` for mutable source state, never locks/`static mut`.
- Avoid `clone` (efficiency and small WASM size are review priorities); prefer `&str` params, `iter()` over `into_iter()`.
- Sources must set `status`, `content_rating`, and `viewer` on series details, use `send_partial_result` in `get_manga_list` when chapters need an extra request, and implement `DeepLinkHandler` where possible.
- When adding a source for a site that matches an existing WordPress/template engine, reuse a template instead of writing standalone code. Check Keiyoushi Extensions for a "themePkg" hint or wpthemedetector.com.

## Commits

- Conventional Commits, squashed on merge. Example: `feat: add en.mangago`, `fix(vi.cmanga): update url`. Keep unrelated source additions in separate PRs.

## Maintenance helpers

- `templates/madara/scripts/update_genres.py <filters.json> <base_url>` refreshes Madara template genres.
- Some source READMEs document site-specific genre-update scripts/snippets — check the README before rewriting filters by hand.
