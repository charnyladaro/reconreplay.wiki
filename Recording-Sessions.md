# Recording Sessions

The recording phase captures everything that happens during a browsing session — all HTTP/HTTPS traffic and every DOM interaction — for later analysis and replay.

---

## Overview

Two components run simultaneously during recording:

| Component | What it does |
|-----------|-------------|
| **mitmproxy** (port 8888) | Intercepts and logs all HTTP/HTTPS network traffic to SQLite |
| **Playwright (Chromium)** | Instruments the browser, captures DOM interactions (clicks, typing, scrolls) via injected JavaScript |

---

## Starting a Recording

1. Open the **Projects** tab and select or create a project.
2. Configure target URL and scope in the **Setup** tab.
3. Go to the **Record** tab, enter a session name (e.g. `login-flow`).
4. Click **Start Recording**.
   - mitmproxy starts on port 8888 (default).
   - Playwright launches Chromium with the system proxy pointed at mitmproxy.
   - A DOM event capture script is injected into every page.
   - A new SQLite session database is created.
5. **Browse your target normally.** The request counter increments in real-time.
6. Click **Stop Recording** when done.
   - mitmproxy and the browser terminate.
   - Session database is finalized.

---

## How the Proxy Works

- The Windows system proxy is set via registry to route all traffic through `127.0.0.1:8888`.
- The registry setting is restored to its previous state when recording stops.
- For HTTPS, mitmproxy presents a fake TLS certificate signed by the mitmproxy CA installed on first launch.
- Port 8888 was chosen specifically to avoid conflict with Burp Suite's default port (8080).

---

## What Gets Captured

### HTTP Traffic (via mitmproxy)

Every request and response is saved, including:

| Field | Description |
|-------|-------------|
| Method | GET, POST, PUT, DELETE, PATCH, etc. |
| URL | Full URL including query string |
| Request headers | All headers sent to the server |
| Request body | Form data, JSON payloads, raw body |
| Response status | HTTP status code |
| Response headers | All headers returned by the server |
| Response body | Up to **500 KB** (larger responses are truncated) |
| Response time | Round-trip time in milliseconds |
| Timestamp | ISO datetime of the request |

### DOM Actions (via Playwright)

Every user interaction is logged:

| Action type | What's recorded |
|-------------|----------------|
| `click` | X/Y coordinates, element ID, classes, tag, text, href, full CSS selector path |
| `dblclick` | Same as click |
| `rightclick` | Same as click |
| `key` | Key pressed (Enter, Tab, Escape, etc.) |
| `type` | Text typed into a field, plus all element metadata |
| `scroll` | Direction (up/down), page URL |

For every `type` or `click` on an input element, additional metadata is captured:

- `input_name` — the `name` attribute
- `input_type` — the `type` attribute (text, password, email, etc.)
- `input_placeholder` — the `placeholder` text
- `input_aria_label` — the `aria-label` attribute

This rich metadata is used by Visual Replay to build accurate CSS selectors when re-driving the browser.

---

## Parameter Extraction

After each response is saved, `param_extractor.py` scans the response for injectable parameters:

| Source | Type key | Examples |
|--------|----------|---------|
| HTML `<input type="hidden">` | `hidden_field` | `csrf_token`, `user_id` |
| JavaScript variables | `js_var` | `var userId = 42`, `const apiKey = "..."` |
| HTML/JS comments | `comment` | `<!-- admin panel at /admin?user_id= -->` |
| API endpoint patterns | `api_endpoint` | `URLSearchParams.get("id")`, fetch URL params |
| URL query strings | `url_param` | `?page=1&sort=asc&q=search` |

Extracted parameters are stored in the `hidden_params` table and shown in the **Analyze** tab → Parameters panel.

---

## Passive Scanning

`passive_scanner.py` runs on every captured HTTP response. It performs no additional requests — it only analyzes what's already captured. Findings are saved to the `findings` table immediately.

| Detection | Severity | What's detected |
|-----------|----------|----------------|
| Stack traces / error disclosure | High/Medium | Python, PHP, Java, .NET tracebacks; SQL error messages |
| Missing security headers | Medium/Low | No HSTS, no CSP, no X-Frame-Options, no X-Content-Type-Options |
| CORS misconfiguration | High | `Access-Control-Allow-Origin: *` on credentialed endpoints |
| Sensitive data in responses | Critical/High | Plaintext passwords, exposed API tokens, base64-encoded credentials |
| Debug mode enabled | High | Django debug page, Flask debug toolbar, dev environment indicators |
| Directory listing | Medium | Apache/Nginx index pages showing directory contents |
| Open redirect indicators | Medium | `?redirect=`, `?next=`, `?url=` parameters in responses |
| Verbose error pages | Low/Info | Error pages revealing server software, paths, framework versions |
| HTTP Basic Auth exposure | High | `Authorization: Basic` in plain HTTP |
| Mixed content | Medium | HTTPS page loading HTTP resources |
| Cookie flags missing | Low/Info | No `HttpOnly`, no `Secure`, no `SameSite` on session cookies |

---

## Session Files

Each recording creates two files in the `sessions/` directory:

| File | Description |
|------|-------------|
| `sessions/<name>.db` | SQLite database with all captured requests, parameters, UI actions, and findings |
| `sessions/<name>.log` | Plain-text diagnostic log from the mitmproxy addon |

Session databases are fully portable — copy the `.db` file to another machine running ReconReplay to continue analysis there.

---

*See also: [[Replay Engine]], [[Analysis View]]*
