# AGENTS.md

## Cursor Cloud specific instructions

### What this repository is
`996.ICU` is primarily a **content/documentation repository** (Markdown lists, translations,
proposals, license texts). There is **no web app, server, or root-level package manifest** to
build or run — the top-level content has no dependencies and nothing to compile.

The only executable code lives under `archived/licenses[WIP]/tools/` (note the literal `[WIP]`
and space in the path — always quote it). These are three independent implementations of a
small "license generator" CLI that writes a `LICENSE` file into the current directory, plus an
unfinished test harness:

| Tool | Language | Location | External deps |
|------|----------|----------|---------------|
| `gen-license` | Python 3 (stdlib only) | `archived/licenses[WIP]/tools/gen-license` | none |
| `gen-license-go` | Go | `archived/licenses[WIP]/tools/gen-license-go` | `spf13/cobra` (fetched on build) |
| `gen-license-rs` | Rust | `archived/licenses[WIP]/tools/gen-license-rs` | `clap 2` (in `Cargo.lock`) |
| `test-gen-license` | Rust (WIP) | `archived/licenses[WIP]/tools/test-gen-license` | broken — see below |

Prebuilt toolchains available in the environment: Python 3.12, Go 1.22, Rust/Cargo 1.83.

### Running each tool (the "hello world" is generating a LICENSE)

- Python (no build/install needed):
  `PYTHONPATH="archived/licenses[WIP]/tools/gen-license" python3 "archived/licenses[WIP]/tools/gen-license/debug.py" mit --996icu en-us`
  Note: the package has **no `__main__.py`**, so `python3 -m genlicense` fails. Use the
  provided `debug.py` entry wrapper (or `pip install .` / `python setup.py install` to get the
  `gen-license` console script).
- Go: build with `go build` inside the tool dir, then run. It reads its license data from
  `licenses/*.txt` **relative to the current working directory**, so run the binary from the
  `gen-license-go` dir (or a dir containing a copy of its `licenses/` folder).
- Rust: `cargo build` inside `gen-license-rs`, then run `target/debug/gen-license-rs mit --996icu en-us`.
  License texts are embedded via `include_str!`, so no data directory is required.

All three write a `LICENSE` file to the current directory and produce byte-identical output for
the same arguments.

### Gotchas
- `go build` / `go mod download` will **auto-add a `go` directive to `gen-license-go/go.mod`**
  (a harmless local modification). Do **not** commit that churn.
- The `test-gen-license` crate is **unfinished and does not compile under `cargo test`**
  (`E0428` duplicate function names, `E0277` API misuse, empty `test_rust.rs`). This is
  pre-existing; do not treat it as a working test suite.
- There is no repo-wide lint/test/build. "Testing" a change here usually means rendering the
  Markdown or running one of the generator CLIs above.
