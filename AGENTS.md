# AGENTS.md

Libraries (Rust `ic-llm`, Motoko `mo:llm`) and example agents for calling the LLM canister on the Internet Computer.

## Layout

- `rust/` — the `ic-llm` Rust library crate.
- `motoko/` — the `mo:llm` Motoko library package (`src/` sources, `test/` tests).
- `examples/quickstart-agent-rust/`, `examples/quickstart-agent-motoko/` — standalone example agent projects (each has its own build config and canisters).

## Toolchain

Tool versions are pinned in `mise.toml`; use [mise](https://mise.jdx.dev/) to install them so you match CI:

- Rust `1.94.0` with `rustfmt`, `clippy`, and the `wasm32-unknown-unknown` target
- `pnpm` `10.9.0`, `node` `22`, `ic-mops` `2.19.2`

`mise` adds `./node_modules/.bin` to `PATH`. Run `pnpm install` at the root for the pinned `@icp-sdk` dev dependencies.

## Build, test, lint, format

Rust library (run inside `rust/`):

```bash
cargo test --verbose
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt -- --check
```

Motoko library (run inside `motoko/`):

```bash
mops test
```

CI (`.github/workflows/tests.yml`) runs exactly these. Clippy must pass with `-D warnings` and `cargo fmt --check` must report no changes.

## Conventions

- PR titles must follow Conventional Commits (`feat:`, `fix:`, `chore:`, `build:`, `ci:`, `docs:`, `style:`, `refactor:`, `perf:`, `test:`, optional `(scope)` and `!`); enforced by `.github/workflows/conventional-commits.yml`.
- `target/`, `node_modules/`, `.dfx/`, and `.icp/cache/` are ignored build/dependency output — do not hand-edit or commit them.
