## Summary

<!-- Briefly describe what this PR changes and why. -->

- Related issue / discussion: #

## Affected Area

- [ ] Frontend UI (`src/web/`)
- [ ] Rust shell / Archive / Updater / WinHTTP (`src/src-tauri/`)
- [ ] Python file engine / SQLite FTS5 (`src/engine/`)
- [ ] Official website / docs (`website/`, `docs/`, `README*.md`)
- [ ] Build / CI / packaging (`build.ps1`, `.github/`)

## Verification

<!-- Check all suites run locally before submitting. -->

- [ ] `node src/web/js/ai/md.selftest.mjs`
- [ ] `node src/web/js/ai/pages.selftest.mjs`
- [ ] `node src/web/js/ai/website.selftest.mjs`
- [ ] `python -m unittest discover -s src/engine -p "test_*.py" -v`
- [ ] `cargo test --release --manifest-path src/src-tauri/Cargo.toml` (0 warnings)

## Safety & Invariants Checklist

- [ ] File-mutating operations preserve dry-run preview and undo logging
- [ ] Any AI write action passes through `AIRegistry` + `AIGuard` + `AIProposals` confirmation
- [ ] Protected paths (`.git`, `.ssh`, system directories, active downloads) remain excluded
- [ ] No `__pycache__/`, `src/src-tauri/target/`, or temporary build artifacts committed
- [ ] Updated `README.md` / `README.en.md` if user-facing behavior changed
