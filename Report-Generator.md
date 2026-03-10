# Report Generator

The Report tab aggregates all findings from a session into a single, filterable, exportable report. It combines passive findings (detected during recording) and replay findings (confirmed during active testing).

---

## Report Preview

When you select a session, the left panel renders a live preview showing:

- **Summary card** — session name, target URL, total requests, parameters, finding count, severity breakdown.
- **Finding cards** — one card per finding, organized by source (Passive / Replay) and severity.

Each finding card expands to show:
- Severity badge (color-coded)
- Source badge: **Passive** (green) or **Replay** (blue)
- Affected endpoint
- Description / impact
- Evidence snippet
- Remediation guidance

---

## Severity Levels

| Severity | Color | Typical examples |
|----------|-------|-----------------|
| **Critical** | Red | RCE, auth bypass, SQL injection with data extraction, SSRF to metadata services |
| **High** | Orange | Reflected/stored XSS, IDOR with sensitive data, OS command injection, path traversal, CORS on authenticated endpoints |
| **Medium** | Yellow | CRLF injection, open redirect, directory listing, missing HSTS on login pages, verbose error messages with stack traces |
| **Low** | Blue | Missing X-Frame-Options, X-Content-Type-Options, non-sensitive info disclosure, weak cookie flags |
| **Info** | Grey | Informational observations — server version in headers, redirect parameters present, debug indicators without confirmed exploitation |

---

## Finding Fields

| Field | Description |
|-------|-------------|
| `severity` | Critical, High, Medium, Low, or Info |
| `finding_type` | Internal identifier (e.g. `replay_xss`, `cookie_no_httponly`) |
| `title` | Human-readable name (e.g. "Reflected Cross-Site Scripting") |
| `description` | Explanation of vulnerability and detection method |
| `endpoint` | URL where the vulnerability was found |
| `parameter` | Which parameter was vulnerable (replay findings) |
| `payload` | Exact payload string that triggered the finding (replay findings only) |
| `evidence` | Response excerpt or other evidence confirming the finding |
| `remediation` | Recommended fix or mitigation guidance |
| `category` | OWASP category (e.g. "A03:2021 - Injection") |
| `source` | `passive` (recorded during capture) or `replay` (confirmed during active testing) |
| `false_positive` | Boolean — excluded from all exports when marked true |

---

## Filters

### Severity Filter

Five toggle buttons: **Critical**, **High**, **Medium**, **Low**, **Info**.

- Filters update the preview instantly.
- **All / None** quick links for fast selection.
- Export respects severity filter — only selected severities are included in the report file.

### Detection Types Filter

Seven toggle buttons: **XSS**, **SQLi**, **Redirect**, **Headers**, **Auth**, **Info Exp.**, **Other**.

| Button | Includes findings from |
|--------|----------------------|
| XSS | Any finding_type containing `xss` |
| SQLi | Any finding_type containing `sqli` |
| Redirect | Any finding_type containing `redirect`, plus `open_redirect` |
| Headers | `mixed_content`, `cookie_no_httponly`, `cookie_no_secure`, `cookie_no_samesite`, `http_basic_auth` |
| Auth | `csrf_token_missing`, `weak_persistent_cookie` |
| Info Exp. | `verbose_error_message`, `sensitive_data_in_url`, `directory_listing`, `plaintext_password_in_response` |
| Other | Anything not covered by the above categories |

- Use **All / None** quick links to select or clear all types at once.
- Detection type filter applies to both the preview and the exported report file.

---

## False Positive Management

Click **Mark as False Positive** on any finding card in the Analysis or Report view:

- Finding is immediately struck through in the preview.
- Completely excluded from all export formats (Markdown, HTML, JSON).
- Flag is persisted in SQLite.
- Reversible with **Unmark False Positive** at any time.

The summary card shows an **FP Excluded** count when false positives are present.

---

## Export Formats

### Markdown (`.md`)
Optimized for bug bounty platform submissions (HackerOne, Bugcrowd, Intigriti) or pentest reports.

Structure:
- Report title with session name and target
- Generated-by line with timestamp
- Executive summary table (target, session, request count, parameter count, finding count, severity breakdown)
- Findings section — organized by passive / replay, then by OWASP category, sorted by severity
- Captured requests table (up to 200 rows)

### HTML (`.html`)
Self-contained styled report with no external dependencies — share directly with clients or stakeholders.

- Color-coded severity badges
- Formatted evidence blocks
- Printable layout
- Navigation anchors between sections

### JSON (`.json`)
Machine-readable format for programmatic processing, SIEM integration, or custom reporting pipelines.

```json
{
  "meta": { "tool": "ReconReplay", "generated_at": "..." },
  "session": { "name": "...", "target": "...", "created_at": "..." },
  "summary": {
    "total_requests": 120,
    "total_params": 45,
    "total_findings": 8,
    "false_positives_excluded": 2,
    "severity_counts": { "High": 3, "Medium": 4, "Info": 1 }
  },
  "findings": [...],
  "requests": [...]
}
```

---

## Save Folder

By default, all reports are saved to the `reports/` directory inside the installation folder, with timestamped filenames:

```
reports/
  login-flow_20260308_100000.md
  login-flow_20260308_100000.html
  login-flow_20260308_100000.json
```

To choose a different location, click **Choose…** next to the Save Folder row in the controls panel. The selected folder path is shown next to the button and used for all subsequent exports in that session. The folder is created automatically if it doesn't exist.

---

## Controls Panel (Right Side)

| Control | Description |
|---------|-------------|
| **Session selector** | Choose which recorded session to generate the report for |
| **Export Format** | Toggle between Markdown, HTML, JSON |
| **Severity Filter** | Toggle severity levels to include/exclude |
| **Detection Types** | Toggle vulnerability categories to include/exclude |
| **Save Folder** | Choose export directory (defaults to `reports/`) |
| **↓ Export Report** | Generate and save the report file |

---

*See also: [[Analysis View]], [[Replay Engine]], [[Getting Started]]*
