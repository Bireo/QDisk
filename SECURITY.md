# Security Policy

## Security Model & Boundaries

QDisk is designed as a **local-only Windows desktop utility** with zero telemetry, zero ads, and explicit user control over every disk mutation:

- **Local-only execution**: File scanning, indexing (SQLite FTS5), cache classification, archive extraction, and undo logging run strictly on the local machine. No directory listings or telemetry are sent to QDisk servers. Optional AI requests are only transmitted to the endpoint explicitly configured by the user, and clicking Stop closes the underlying WinHTTP handle immediately.
- **Dry-run & explicit delete confirmation**: Folder organization previews every planned move and skip reason before touching disk and records an undo journal. AI-proposed delete or cleanup actions are rendered as explicit checkbox confirmation cards (`AIRegistry` + `AIGuard` + `AIProposals`) and never execute automatically.
- **Protected paths & least privilege**: `.git`, `.ssh`, Windows system directories, personal documents, chat histories, and in-progress downloads are excluded from destructive defaults. QDisk runs without administrator privileges by default and requests UAC elevation only on demand for restricted directories (such as `WindowsApps`). Clicking paths in the UI highlights them inside QDisk rather than launching `.exe` files.
- **Archive extraction guards**: The Rust archive subsystem (`src/src-tauri/src/archive/`) validates entry paths against Zip-Slip path traversal, enforces archive-bomb expansion checks, and keeps single-slot undo recovery for overwritten files.
- **Cryptographic verification**: Official releases publish `SHA256SUMS.txt`. The built-in updater (`src/src-tauri/src/updater.rs`) verifies SHA-256 digests before installing updates and automatically rolls back failed portable swaps. On-demand downloads of official `UnRAR64.dll` are likewise verified against a pinned SHA-256 digest before loading.

## Supported Versions

Security fixes are applied to the latest release line (`1.x`) on Windows 10 / 11 (x64).

| Version | Supported |
|---|---|
| Latest `1.x` release | Yes |
| Older `1.x` releases | Upgrade to latest |

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities in public GitHub Issues or Discussions before a fix is available.

Instead, report vulnerabilities privately through GitHub's built-in advisory channel:

- **GitHub Security Advisories**: https://github.com/Bireo/QDisk/security/advisories/new

### What to Include

- QDisk version (`QDisk_*_x64-setup.exe` or `QDisk_*_x64-portable.zip`) and Windows version
- Affected component (e.g., archive extraction, AI guard / confirmation flow, WinHTTP proxy, updater, path protection, or privilege boundary)
- Step-by-step reproduction instructions or a minimal proof-of-concept sample
- Expected vs. actual behavior and potential impact

### Response Expectations

- Initial acknowledgement within **72 hours**.
- Status update or mitigation plan within **7 days** once reproduced.
- Coordinated disclosure after a patched release and updated `SHA256SUMS.txt` are published.
