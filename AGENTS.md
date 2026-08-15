# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is

This is the **996.ICU** repository. It is overwhelmingly a **content / documentation** project:
Markdown lists (`blacklist/`, `whitelist/`, `awesomelist/`, `remotelist/`, `proposal/`,
`i18n/`, `externals/`) plus image assets and license texts. There is **no web app, server,
or build pipeline** for the site in this repo — the public site is generated elsewhere. So for
the content there is nothing to install, build, lint, or run; changes are just Markdown/asset edits.

### The only runnable code

The one place with executable code is `archived/licenses[WIP]/tools/` — three independent
implementations of a "996ICU license generator" CLI plus a (broken) test harness. These are
archived/WIP and unrelated to the site content, but they are what "run the application" maps to.

| Tool | Dir | Build | Run (generate MIT + 996ICU en-us) |
|------|-----|-------|-----|
| Python `gen-license` | `gen-license/` | none (pure stdlib) | `python3 debug.py mit --996icu en-us` |
| Go `gen-license-go` | `gen-license-go/` | `go build .` | `./gen-license-go gen mit --996icu en-us` |
| Rust `gen-license-rs` | `gen-license-rs/` | `cargo build` | `./target/debug/gen-license-rs mit --996icu en-us` |

Lint/check: Python `python3 -m py_compile genlicense/__init__.py debug.py`; Go `go vet ./...`;
Rust `cargo check`. All pass.

### Non-obvious gotchas

- **Every generator writes to `./LICENSE` in the current working directory.** The `gen-license/`
  tool dir already contains a tracked `LICENSE` file, so running the tool inside its own
  directory **overwrites that tracked file**. Always run the generators from a throwaway/empty
  directory (e.g. `mkdir -p /tmp/run && cd /tmp/run`) to avoid dirtying the working tree.
- The **Go** tool reads its templates from a `licenses/` directory **relative to the cwd at
  runtime** — copy `gen-license-go/licenses/` next to where you run it (or run from the tool dir,
  minding the `LICENSE`-overwrite note above). The Python and Rust tools embed their templates,
  so they work from any directory.
- `archived/licenses[WIP]/tools/test-gen-license/` is **broken WIP** — it fails to compile under
  `cargo test` (duplicate test-function names, malformed `Command::args` calls). Do not rely on it;
  fixing it requires source changes.
- The Python **console script** (`gen-license`, via `pip install .`) is optional and needs the
  `python3.12-venv`/pip tooling; it is not required since `python3 debug.py ...` works directly.
