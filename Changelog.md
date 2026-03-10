# Changelog

All notable changes to ReconReplay are documented here.

---

## v2.0.0 — March 2026

Major release. Complete redesign of the UI, backend architecture, and replay engine.

### Authentication & Accounts
- Supabase-based authentication (email + password).
- Encrypted session storage via `safeStorage` (DPAPI on Windows) — session persists across launches.
- Auto-refresh of JWT on expiry using stored refresh token.
- Standalone frameless login window (480×640 px) with minimize/close controls.

### Project Management
- Pro tier: create named projects to organize sessions by target or engagement.
- 9-tab project workspace: Overview, Setup, Record, Sessions, Sequence, Analyze, Replay, Report, Notes.
- Link and unlink sessions across projects.
- Per-project scope configuration (in-scope paths, out-of-scope paths, filter toggle).
- Project notes — free-form text saved per project.

### Dashboard
- Home screen showing all projects with session counts and last activity dates.
- Activity timeline across all projects.
- Severity statistics bar charts.

### Visual Replay (Playwright)
- Full browser automation replay using Playwright Chromium.
- Baseline pass followed by per-payload injection passes.
- **Network-level injection** via `page.route()` — intercepts and modifies requests before they leave the browser. Bypasses all client-side validation.
- **DOM-level injection** via native `HTMLInputElement.prototype` setter — bypasses React, Vue, and Angular synthetic event systems.
- `page.on("dialog")` handler catches `alert()` / `confirm()` / `prompt()` for Confirmed XSS detection.
- Rich selector strategy (9-tier fallback: id → name → placeholder → type → aria-label → href → CSS path → class → text).
- Recorded scroll actions skipped (lazy loading handled by click fallback).
- Input element metadata captured during recording: `input_name`, `input_type`, `input_placeholder`, `input_aria_label`.

### Injection Inspector
- Real-time panel showing URL, parameter, payload, status, response time, and result for every injection attempt.
- Driven by push notifications from the Python backend.

### Per-Parameter Targeting
- Expand any request row in the Replay tab to see individual parameter checkboxes.
- Test only the parameters you care about.
- Parameters grouped by type: URL query, form body, JSON body.

### Payload Picker
- Modal for granular per-payload selection within each profile.
- Select All / Deselect All per profile.
- Live badge on the ⚙ button shows selected payload count.

### Vulnerability Profiles (11 total)
- XSS, SQLi, IDOR, OS Command, Path Traversal, CRLF, Open Redirect.
- New in v2.0.0: Known Vulnerabilities, Resource Exhaustion, Error Handling, SSRF.
- XSS detection: 6 encoding variants (direct, case-insensitive, HTML-decoded, URL-decoded, and combinations).
- SQLi detection: DB error patterns + time-based (>4s, >3× baseline) + boolean differential.

### Window Controls
- Custom minimize, maximize/restore, and close buttons in the title bar.
- Frameless windows with `-webkit-app-region: drag` topbar for window dragging.

### Report Generator
- **Detection type filter**: select which vulnerability categories to include (XSS, SQLi, Redirect, Headers, Auth, Info Exposure, Other).
- **Custom save folder**: native OS folder picker to choose where reports are saved.
- Severity filter now affects both preview and exported report file.
- False positive management: mark/unmark findings as FP; excluded from all exports.
- Multi-format export: Markdown (HackerOne-ready), HTML (self-contained), JSON (machine-readable).

### Distribution
- Ships as a self-contained Windows NSIS installer (no Python or Node.js required).
- Python backend compiled to `backend.exe` via PyInstaller (onedir mode).
- Includes bundled Chromium browser (via Playwright), mitmproxy, and all dependencies.
- DPAPI session encryption for secure credential storage.

---

## v1.0.0 — Initial Release

- Basic HTTP proxy recording via mitmproxy.
- Passive scanning: stack traces, missing headers, CORS misconfigurations.
- HTTP replay with XSS and SQLi profiles.
- Parameter extraction from HTML forms and URL query strings.
- Markdown and JSON report export.
- Electron desktop app with Analysis and Replay views.
- Local SQLite storage per session.

---

*Full release notes and downloads: [GitHub Releases](https://github.com/charnyladaro/reconreplay/releases/tag/Reconreplayv2.0.0)*
