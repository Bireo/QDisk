# Contributing to QDisk

Thanks for taking the time to contribute to **QDisk (轻盘)**. This guide covers the local environment requirements, test commands, and safety invariants you should follow before opening a pull request.

## Prerequisites

- **OS**: Windows 10 / 11 (x64)
- **Checkout path**: Must be **ASCII-only** (e.g., `C:\dev\QDisk`). Non-ASCII path segments break the GNU linker toolchain and WebView2 initialization.
- **Tooling**:
  - Rust `1.80+`
  - Python `3.11+`
  - Node.js `20+` (used to run `.mjs` self-tests; the frontend itself has no bundler or `node_modules`)
  - PowerShell 7 (`pwsh`)
  - NSIS `3.x` (only required when building full release installers)

## Repository Layout

| Path | Responsibility |
|---|---|
| `src/web/` | Plain HTML / CSS / ES Modules UI (12 pages, no build step) |
| `src/src-tauri/` | Tauri v2 + Rust shell (`archive/`, `updater.rs`, `updater_host.rs`, `main.rs`) |
| `src/engine/` | Python 3.11 + SQLite FTS5 file engine (`tidy.py`, `test_*.py`) and `walkr/` (`indexwalk` Rust walker) |
| `website/` | Static site deployed to GitHub Pages (`bireo.github.io/QDisk`) |
| `docs/01-当前版/` | Current architecture specs, safety boundaries, and release guides |
| `build.ps1` | Unified test, version-bump, and packaging pipeline |

## Running Tests Locally

Run the relevant test suites before submitting any PR:

```powershell
# Frontend & AI module self-tests
node src/web/js/ai/md.selftest.mjs
node src/web/js/ai/pages.selftest.mjs
node src/web/js/ai/website.selftest.mjs
node src/web/js/ai/actions.selftest.mjs
node src/web/js/ai/agent.selftest.mjs
node src/web/js/ai/body.selftest.mjs
node src/web/js/ai/scope.selftest.mjs
node src/web/js/ai/strength.selftest.mjs

# Python engine unit tests
python -m unittest discover -s src/engine -p "test_*.py" -v

# Rust unit & archive tests (must compile cleanly with 0 warnings)
cargo test --release --manifest-path src/src-tauri/Cargo.toml
```

### Full Local Build & Packaging

When verifying end-to-end packaging (installer + portable ZIP + manifest), always use `build.ps1` rather than calling `cargo-tauri build` directly so version numbers stay synchronized between `src/src-tauri/tauri.conf.json` and `src/src-tauri/Cargo.toml`:

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -Status
pwsh -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -Bump patch
```

## Non-Negotiable Engineering Rules

1. **Dry-run and undo first**: Any file organization or migration feature must preview planned mutations before writing to disk and record reversible undo state.
2. **AI write safety boundary**: Read-only tools may run automatically, but any disk-mutating AI action must pass through `AIRegistry` + `AIGuard` + `AIProposals` confirmation cards. Never bypass protected path lists (`.git`, `.ssh`, Windows system directories, in-progress downloads).
3. **Clean frontend lifecycle**: Every page module under `src/web/` must clean up timers, document listeners, and top-bar actions (`UI.setActions()`) inside `unmount()`. Keep the frontend dependency-free (plain ES Modules).
4. **Archive safety**: Archive codecs under `src/src-tauri/src/archive/` must preserve Zip-Slip path validation, expansion-ratio limits, and chunk-level pause/cancel semantics.
5. **Repository hygiene**:
   - Do not commit `__pycache__/`, `src/src-tauri/target/`, or temporary build artifacts.
   - Keep `.ps1` scripts encoded in **UTF-8 with BOM**.
   - Avoid introducing heavy third-party dependencies unless discussed in an Issue first.

## Pull Request Checklist

- Describe the root cause or user-visible change concisely.
- Link related Issues or Discussions if applicable.
- Confirm all affected Node self-tests, Python unit tests, and `cargo test --release` pass locally.
- If modifying UI behavior or documentation, update both `README.md` and `README.en.md` when relevant.
