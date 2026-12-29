<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg" />
  <img src="docs/assets/banner-light.svg" alt="QDisk — Windows local file organizer, cache cleaner, and archive utility" width="100%" />
</picture>

<p>
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

<p>
  <a href="https://bireo.github.io/QDisk/?lang=en"><img src="https://img.shields.io/badge/Live%20Site-bireo.github.io%2FQDisk-D97706?style=flat-square" alt="Live Site" /></a>
  <a href="https://github.com/Bireo/QDisk/releases/latest"><img src="https://img.shields.io/github/v/release/Bireo/QDisk?style=flat-square&color=2ea043&label=Release" alt="Latest Release" /></a>
  <a href="https://github.com/Bireo/QDisk/releases"><img src="https://img.shields.io/github/downloads/Bireo/QDisk/total?style=flat-square&color=0f766e&label=Downloads" alt="Total Downloads" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-475569?style=flat-square" alt="MIT License" /></a>
  <a href="#download--install"><img src="https://img.shields.io/badge/Windows-10%2F11%20x64-1e293b?style=flat-square" alt="Windows 10/11 x64" /></a>
</p>

<p>
  <a href="#demo">Demo</a> ·
  <a href="#download--install">Download &amp; Install</a> ·
  <a href="#why-qdisk">Why QDisk</a> ·
  <a href="#core-features">Core Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#benchmarks--local-build">Benchmarks &amp; Local Build</a>
</p>

<a href="https://bireo.github.io/QDisk/?lang=en">
  <img src="docs/assets/social-preview.png" alt="QDisk Preview" width="100%" />
</a>

</div>

---

## Demo

https://github.com/user-attachments/assets/5f6b97b1-588c-4c9b-a246-e84c9946924a

<p align="center"><sub>1080p Windows capture (Light &amp; Dark themes). Also available with chapter markers on the <a href="https://bireo.github.io/QDisk/?lang=en#film">website</a> or as a direct <a href="https://github.com/Bireo/QDisk/releases/download/v1.46.2/qdisk-promo.mp4">MP4 download (8.5 MB)</a>.</sub></p>

---

## Download & Install

Targets **Windows 10 / 11 (x64)**. Runs unprivileged by default and requests UAC elevation only when inspecting or migrating restricted directories.

| Package | Artifact Pattern | Size | Notes |
|---|---|---|---|
| Installer | `QDisk_*_x64-setup.exe` | ~`20.7 MB` | Per-user NSIS installer from [GitHub Releases](https://github.com/Bireo/QDisk/releases/latest) |
| Portable | `QDisk_*_x64-portable.zip` | ~`25.1 MB` | Extract and launch `tidy-assistant.exe`; auto-rolls back if an in-place swap fails |
| Checksums | `SHA256SUMS.txt` | — | Published with every release; the built-in updater verifies SHA-256 before applying |

- **Data persistence**: Settings, custom YAML rules, and undo journals live in `%LOCALAPPDATA%\整理助手数据`, separate from the app folder, so upgrades and reinstalls never overwrite user state.
- **Website & feedback**: [bireo.github.io/QDisk](https://bireo.github.io/QDisk/?lang=en). To suggest additions to the built-in protection list or report false positives, open a thread in [Discussions](https://github.com/Bireo/QDisk/discussions) or [Issues](https://github.com/Bireo/QDisk/issues).

---

## Why QDisk

Most Windows cleanup and archive utilities fail on predictable engineering basics: mutating disk without a preview, omitting rollback journals, or bundling adware and background telemetry. QDisk keeps disk operations inspectable, local, and reversible:

| Dimension | QDisk | Typical Cleaners / Archivers |
|---|---|---|
| Safe file sorting | Mandatory dry-run showing every destination and skip reason; 1,000 moved files undo cleanly in ~`1.39 s` | One-click blind mutation with no transaction journal or path rollback |
| Archive engine | 7 formats (ZIP / 7Z / RAR / TAR / TAR.GZ / BZ2 / XZ), 4-tier Rust concurrency up to `304.3 MB/s`, zero ads, Zip-Slip & archive bomb guards | Popup ads, upsell nags, or rigid extraction loops that cannot pause/cancel cleanly |
| Local AI disk audit | Tool-calling against local scanners with visible args/runtime; delete actions require explicit checkbox approval cards; `0.31 ms` WinHTTP cancel | Cloud directory telemetry or opaque automated deletion |
| Privilege & safety | Skips `.git`, `.ssh`, system directories, and partial downloads by default; runs unprivileged until elevation is explicitly needed | Always-elevated background services prone to touching active repos or user data |

---

## Core Features

Browse full-size screenshots on the [website](https://bireo.github.io/QDisk/?lang=en). Below are the core modules in actual Windows runs.

### 1. Folder Organization with Dry-Run and Undo

Scanning Downloads or any target directory lists the planned destination and skip reason for every file before touching disk. Git repositories, system directories, and active browser downloads are skipped automatically.

In local testing, sorting 1,000 mixed files completes in ~`1.79 s`, and undoing the batch back to original paths takes ~`1.39 s`. Custom YAML rules are supported alongside built-in presets.

![File Organizer Preview](docs/assets/screenshots/02-organize.png)

### 2. Local Disk Inspection with AI Assistant

The built-in AI assistant reads real folder footprints via local scanner tools, with every tool call, argument list, and execution time inspectable in the chat thread. Any delete or cleanup proposal is rendered as a checkbox confirmation card and never runs automatically.

Clicking paths highlights them inside QDisk's built-in file browser (with a separate button to open Explorer) so `.exe` binaries are never launched by accident. Restricted folders such as `WindowsApps` trigger on-demand UAC elevation. Clicking Stop closes the underlying WinHTTP handle directly (median `0.31 ms` measured).

![Local AI Assistant UI](docs/assets/screenshots/07-en-ai-ui.png)

### 3. Multi-Format Archive Manager

Browse, preview, extract, and create **ZIP / 7Z / RAR / TAR / TAR.GZ / BZ2 / XZ** archives with zero ads or popups.

Includes 4 CPU/IO concurrency presets with chunk-level Pause and Cancel for large archives. Name collisions support Overwrite or Keep Both (auto-rename), overwritten files retain single-slot undo recovery, and extraction blocks Zip-Slip path traversal and abnormal expansion ratios.

![Archive Manager UI](docs/assets/screenshots/03-archive.png)

### 4. Tiered Cache Cleanup, Large File Audit, and Drive Migration

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/screenshots/04-cache.png" alt="Tiered Cache Cleaner" width="100%" /><br />
      <sub>Tiered cache cleanup (only rebuildable caches pre-selected)</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/screenshots/05-space-tools.png" alt="Large Files and Authenticode Signatures" width="100%" /><br />
      <sub>Large file ranking and Authenticode publisher signature check</sub>
    </td>
  </tr>
</table>

- **Tiered cache cleanup**: Only rebuildable targets (browser, temp, build caches) are pre-selected; personal documents, chat histories, system directories, and `.git` / `.ssh` are protected by default.
- **Large file audit**: Ranks largest files on disk and reads Authenticode digital signatures on executables to identify publishers.
- **Cross-drive migration**: Pre-checks free space, copies data, verifies hashes, writes a transaction log, and swaps atomically.

---

## Architecture

QDisk separates a framework-free frontend (~`2.0 MB` plain ES Modules, no `node_modules`) from a Rust native shell and a persistent Python + SQLite FTS5 file engine:

```mermaid
flowchart LR
    UI["Plain ES Modules UI (12 pages / no bundler)"]

    subgraph Rust["Tauri v2 + Rust Native Shell"]
        ARC["archive/ (4-tier multi-core ZIP·7Z·RAR·TAR)"]
        HTTP["WinHTTP Proxy (0.31 ms cancel / UAC reveal)"]
        WALK["indexwalk (Fast directory walker)"]
        UPD["updater.rs (SHA-256 verify & rollback)"]
    end

    subgraph Py["Python 3.11 + SQLite FTS5 Engine"]
        PLAN["Dry-Run Planner & Undo Journal"]
        CLEAN["Tiered Cache & Drive Migration"]
        FTS["SQLite FTS5 Search Index"]
    end

    DATA["%LOCALAPPDATA%\\整理助手数据 (Config / Rules / Undo Logs)"]
    DISK["Local NTFS Disk (Protected: .git / .ssh / System)"]

    UI <--> Rust
    Rust <--> Py
    WALK --> FTS
    ARC --> DISK
    PLAN --> DATA
    PLAN --> DISK
    CLEAN --> DISK
```

---

## Benchmarks & Local Build

<details>
<summary>Measured Benchmarks (local hardware, no estimates)</summary>

Test machine: AMD Ryzen 9 5900HX (8C/16T) · Windows 11 x64 · NVMe SSD.

| Benchmark | Workload | Measured Result | Notes |
|---|---|---|---|
| AI Stop (`ai_cancel`) | Local `TcpListener` stalling `WinHttpReceiveResponse` (5 runs) | Median `0.31 ms` (239–323 µs) | Cross-thread WinHTTP handle close |
| 1,000-File Sort & Undo | 1,000 mixed files (10 extensions, 5 categories) | Dry-run `306.5 ms` · Move `1.79 s` · Undo `1.39 s` | `1000/1000` moved and restored |
| 10,001-File Index & Search | 50 folders × 200 files + target PDF (30 FTS5 queries) | Index `68.4 ms` · Median `6.53 ms` | Rust `indexwalk` + SQLite FTS5, P95 `7.23 ms` |
| Engine Boot & RPC | `tidy.py --engine` cold start + 20 warm `ping` calls | Cold boot `224.4 ms` · Warm RPC `0.10 ms` | Persistent local engine |
| Package Footprint | Official Release artifacts | Shell `5.56 MB` · Installer `20.7 MB` · Portable `25.1 MB` | Plain JS UI ~`2.0 MB` (no `node_modules`) |
| Automated Tests | Run by `build.ps1` before packaging | 370+ tests passing, 0 Rust warnings | 237 Python + 62 Rust + JS/website suites |

#### 4-Tier Rust Archive Throughput (64 MB Mixed Set: 75% JSON + 25% PNG, 32 Files)

| Tier | Threads (16T) | CPU / IO Duty | Create Time & Speed | vs. Saver | Warm-Cache Extract |
|---|---|---|---|---|---|
| Saver (`saver`) | `1` | `35% / 25%` | `3,025.6 ms` · `21.2 MB/s` | `1.0×` | `852.6 MB/s` |
| Balanced (`balanced`) | `6` | `65% / 50%` | `696.3 ms` · `91.9 MB/s` | `4.3×` | `2,998.6 MB/s` |
| Performance (`performance`) | `10` | `85% / 75%` | `210.3 ms` · `304.3 MB/s` | `14.4×` | `3,844.1 MB/s` |
| Hyper (`hyper`) | `16` | `100% / 100%` | `235.1 ms` · `272.3 MB/s` \* | `12.8×` | `2,661.5 MB/s` |

> \* On a 64 MB short burst, 16-thread pool setup overhead slightly trails 10 threads; `hyper` scales better on multi-GB archives.

</details>

<details>
<summary>Stack, Local Build & Extension Points</summary>

#### Stack

- **Desktop shell & native modules**: Tauri v2 + Rust (`archive/` multi-core archiver, `updater.rs` updater, `main.rs` WinHTTP proxy and native path reveal, `indexwalk`)
- **File engine**: Python 3.11 + SQLite FTS5
- **Frontend**: Plain HTML / CSS / ES Modules (no bundler)
- **Third-party crates & libraries**: `tauri-plugin-single-instance`, `windows-sys`, `zip`, `sevenz-rust2`, `lzma-rust2`, `flate2`/`zlib-rs`, `bzip2`, `tar`, `sha2`, `walkdir`, `rfd`, `libloading`, and on-demand official `UnRAR64.dll` verified via SHA-256 (see [THIRD_PARTY.md](THIRD_PARTY.md))

#### Build Locally

Requirements: Windows x64 (**ASCII-only repo path**), Rust 1.80+, Python 3.11+, Node.js 20+, PowerShell 7 (`pwsh`), NSIS 3.x.

```powershell
git clone https://github.com/Bireo/QDisk.git
cd QDisk

# Frontend & website tests
node src/web/js/ai/md.selftest.mjs
node src/web/js/ai/pages.selftest.mjs
node src/web/js/ai/website.selftest.mjs

# Python & Rust unit tests
python -m unittest discover -s src/engine -p "test_*.py" -v
cargo test --release --manifest-path src/src-tauri/Cargo.toml

# Full test gate + build installer, portable ZIP & latest.json
pwsh -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -Bump patch
```

#### Extension APIs

| Layer | File | API |
|---|---|---|
| UI pages & hooks | `src/web/js/app.js` | `App.registerPage({ id, zh, en, icon }, { mount, unmount })` / `App.on(event, fn)` |
| AI actions | `src/web/js/ai/registry.js` | `AIRegistry.register(name, { label, risk, schema, run })` |
| Python RPC | `src/engine/tidy.py` | `tidy.register_engine_method("custom.op", handler, meta={...})` |
| Rust archive codec | `src/src-tauri/src/archive/registry.rs` | Implement `ArchiveCodec` trait and register |

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) before submitting changes.

</details>

<details>
<summary>Support (Optional)</summary>

QDisk is free, open-source, and ad-free. If it saves you time, you can leave a Star on GitHub or buy the author a coffee:

<div align="center">
  <table>
    <tr>
      <td align="center" width="240">
        <img src="website/assets/sponsor/wechat.jpg" width="180" alt="WeChat Pay QR" /><br />
        <sub>WeChat Pay</sub>
      </td>
      <td align="center" width="240">
        <img src="website/assets/sponsor/alipay.jpg" width="180" alt="Alipay QR" /><br />
        <sub>Alipay</sub>
      </td>
    </tr>
  </table>
</div>

</details>

---

<div align="center">

<a href="https://star-history.com/#Bireo/QDisk&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Bireo/QDisk&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Bireo/QDisk&type=Date" />
    <img alt="QDisk Star History" src="https://api.star-history.com/svg?repos=Bireo/QDisk&type=Date" width="640" />
  </picture>
</a>

<p>
  Licensed under <a href="LICENSE">MIT</a> · <a href="CONTRIBUTING.md">Contributing</a> · <a href="SECURITY.md">Security</a> · <a href="CODE_OF_CONDUCT.md">Code of Conduct</a>
</p>

More from Bireo: [Biro](https://github.com/Bireo/Biro) · [Qlink](https://github.com/Bireo/Qlink) · [QDisk](https://github.com/Bireo/QDisk) · [ShipForge](https://github.com/Bireo/ShipForge) · [solidworks-modeling-skill](https://github.com/Bireo/solidworks-modeling-skill)

</div>
