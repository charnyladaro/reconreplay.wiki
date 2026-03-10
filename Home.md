# ReconReplay Wiki

**ReconReplay** is a desktop security testing tool for web application penetration testers and bug bounty hunters. It records real browser sessions through a proxy, then replays them with automated payload injection to find vulnerabilities — all running locally on your machine.

> **Current version:** v2.0.0 · Windows 10/11 (64-bit) · [Download →](https://github.com/charnyladaro/reconreplay/releases/tag/Reconreplayv2.0.0)

---

## How It Works

```
Record → Analyze → Replay → Report
```

1. **Record** — Browse your target normally. ReconReplay captures all HTTP/HTTPS traffic via mitmproxy and every DOM interaction via Playwright.
2. **Analyze** — Inspect captured requests, extracted parameters, and passive findings (headers, stack traces, CORS, etc.) detected during recording.
3. **Replay** — Re-run the session with payloads injected into selected parameters. Supports 11 vulnerability profiles across HTTP and full visual browser replay.
4. **Report** — Export findings as Markdown, HTML, or JSON with severity filtering, false positive management, and custom save folder.

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Installation]] | System requirements, install steps, CA certificate setup |
| [[Getting Started]] | First launch checklist, creating your first project and session |
| [[User Interface]] | Overview of every tab and UI element |
| [[Recording Sessions]] | How recording works, what gets captured, proxy setup |
| [[Replay Engine]] | HTTP replay, Visual replay, payload injection, detection logic |
| [[Payload Profiles]] | All 11 vulnerability profiles and their detection methods |
| [[Analysis View]] | Inspecting captured traffic, parameters, and passive findings |
| [[Report Generator]] | Exporting reports, severity filters, detection type filters |
| [[Configuration]] | `default_config.json` field reference, scope, custom headers |
| [[Architecture]] | System design, IPC protocol, database schema |
| [[File Structure]] | Every file and folder explained |
| [[FAQ and Troubleshooting]] | Common errors and fixes |
| [[Changelog]] | v1.0.0 → v2.0.0 change history |

---

## Key Facts

| Property | Value |
|----------|-------|
| Platform | Windows 10 / 11 (64-bit) |
| Proxy port | 8888 (configurable) |
| Backend port | 65432 (TCP, local only) |
| Storage | Local SQLite — no data leaves your machine |
| Auth | Supabase (login only — pentest data is never uploaded) |
| Payload profiles | 11 built-in (XSS, SQLi, IDOR, OS Command, Path Traversal, CRLF, Open Redirect, Known Vulns, Resource Exhaustion, Error Handling, SSRF) |
| Report formats | Markdown, HTML, JSON |

---

## Quick Links

- [Download v2.0.0](https://github.com/charnyladaro/reconreplay/releases/tag/Reconreplayv2.0.0)
- [Report a Bug](https://github.com/charnyladaro/reconreplay/issues)
- [License](https://github.com/charnyladaro/reconreplay/blob/master/LICENSE)
- [Changelog](https://github.com/charnyladaro/reconreplay/blob/master/CHANGELOG.md)
