# Replay Engine

The replay engine is the active testing phase. It re-runs the recorded session with payloads injected into selected parameters, comparing each response against a clean baseline to detect vulnerabilities.

---

## Two Replay Modes

| Mode | How it works | Best for |
|------|-------------|----------|
| **HTTP Replay** | Headless — re-sends raw HTTP requests with payloads | Speed, API testing, most vulnerability types |
| **Visual Replay** | Playwright-driven — a real Chromium browser replays every recorded action with payloads | JavaScript-heavy apps, DOM-based XSS, form interactions that require a real browser |

---

## HTTP Replay Mode

**How it runs:**

1. Loads all captured requests from SQLite.
2. For each active payload profile, iterates through every payload string.
3. Re-sends each selected request with the payload injected into each selected parameter.
4. Compares the response against the original baseline response.
5. Runs detection logic for the active vulnerability type.
6. Saves confirmed findings with evidence and remediation to SQLite.
7. Pushes real-time progress to the Injection Inspector via TCP.

**Header handling:**

The following headers are stripped from all replayed requests to ensure correct detection:

- `accept-encoding` — stripped to force plain-text responses (prevents gzip corruption in detection logic)
- Hop-by-hop headers: `connection`, `keep-alive`, `proxy-authenticate`, `proxy-authorization`, `te`, `trailers`, `transfer-encoding`, `upgrade`

---

## Visual Replay Mode (Playwright)

Enable with the **Show Browser** toggle in the Replay config bar.

### Phase 1: Baseline Pass

Before any payloads are injected, a complete clean replay runs first:

- All recorded UI actions are replayed in order (clicks, typing, scrolls).
- Every page response is captured into `baseline_map` (URL → response body, status code, response time).
- This baseline is used as the comparison point for all payload passes.

### Phase 2: Payload Pass (per payload)

For each payload, the full session is replayed again with injection active at two levels simultaneously:

#### Network-Level Injection (`page.route`)

Intercepts every outgoing network request before it leaves the browser:

- Injects payload into **URL query parameters**.
- Injects payload into **form body fields** (`application/x-www-form-urlencoded`).
- Injects payload into **JSON body fields** (`application/json`).
- The modified request is forwarded via `route.fetch()`, real response returned via `route.fulfill()`.

This approach bypasses all client-side validation entirely — HTML `maxlength`, `pattern`, `required`, `type` constraints have no effect.

#### DOM-Level Injection (`_fill_payload_field`)

For recorded form interactions, injection also happens at the UI layer:

1. Strips validation attributes: `type`, `pattern`, `maxlength`, `required`, `min`, `max`.
2. Sets the field value via the native `HTMLInputElement.prototype` setter (bypasses React/Vue/Angular synthetic event systems).
3. Dispatches `input` and `change` events to trigger framework re-renders.
4. The field is highlighted with a blue/orange border for 600–900ms to indicate the injection point.

---

## Selector Strategy

When Visual Replay needs to locate a recorded element in the live page, it tries selectors in this priority order:

| Priority | Selector type | Example |
|----------|--------------|---------|
| 1 | `id` attribute | `#username` |
| 2 | `input[name]` | `input[name="email"]` |
| 3 | `input[placeholder]` | `input[placeholder="Enter password"]` |
| 4 | `input[type=password]` | `input[type="password"]` |
| 5 | `[aria-label]` | `[aria-label="Search"]` |
| 6 | `a[href]` | `a[href="/dashboard"]` |
| 7 | Full CSS selector path | `form.login > div > input` |
| 8 | CSS classes | `.input-field.primary` |
| 9 | `:has-text()` | `button:has-text("Login")` |

---

## Detection Logic

### 6 Encoding Variants

Every detection check is run against **6 variants** of the payload to catch encoding differences between injection point and reflection point:

1. Direct string match
2. Case-insensitive match
3. HTML entity decoded
4. URL decoded
5. HTML decoded → URL decoded
6. URL decoded → HTML decoded

### Per-Profile Detection

| Profile | Detection method |
|---------|-----------------|
| **XSS** | Payload reflection in response body (6 encoding variants). `page.on("dialog")` catches `alert()` / `confirm()` / `prompt()` — dialog event = **Confirmed XSS**. |
| **SQLi** | Regex match against DB error strings (MySQL, PostgreSQL, MSSQL, Oracle, SQLite). Time-based: response time >4s AND >3× baseline. Boolean differential: different valid 200 response with modified ID. |
| **IDOR** | Adjacent numeric ID substitution (e.g. ID 5 → 4, 6). Triggers if response is a valid `200` with different content for a resource the user shouldn't access. |
| **OS Command** | Response body contains: `ttl=`, `bytes from` (ping output), `uid=`, `root:` (id/whoami). Also triggers on response time >9s (from sleep commands). |
| **Path Traversal** | Response body contains `/etc/passwd` content pattern or Windows hosts file content (`127.0.0.1 localhost`). |
| **CRLF** | Response headers contain injected canary header `X-Audit` via `%0d%0a` sequences. |
| **Open Redirect** | HTTP `3xx` response with `Location` header pointing to injected domain (`vulnexample.com`). |
| **Known Vulnerabilities** | HTTP `500` responses triggered by Struts OGNL, Spring Expression Language, Log4Shell (`${jndi:}`), and similar patterns. |
| **Resource Exhaustion** | HTTP `500` response or request timeout >10 seconds after sending large/nested payloads. |
| **Error Handling** | Response body contains verbose exception strings (class names, file paths, line numbers) absent in baseline. |
| **SSRF** | Response body contains internal IP address ranges, cloud metadata content (`ami-id`, `instance-id`), or unexpected out-of-band indicators. |

---

## Speed Modes

| Mode | Delay | Use case |
|------|-------|----------|
| **Normal** | 500ms between requests | Default. Safe for most targets. Avoids triggering basic rate limiting. |
| **Fast** | 100ms between requests | Time-sensitive testing on tolerant targets or internal apps without WAF. |
| **Stealth** | 1.5–4.0s random | Mimics human browsing. Use on targets with strict rate limiting, anomaly detection, or IDS. |

---

## Injection Inspector

The Injection Inspector panel updates in real-time during replay. For each injection attempt it shows:

| Column | Description |
|--------|-------------|
| URL | Target request endpoint |
| Parameter | Which parameter the payload was injected into |
| Payload | The exact payload string used |
| Status | HTTP response status code |
| Time (ms) | Response round-trip time |
| Result | `CLEAN` or `FINDING` |

---

## Payload Picker

Click **⚙ Payloads** to open the Payload Picker modal:

- Organized by profile — one section per active vulnerability type.
- Individual checkboxes per payload string.
- **Select All / Deselect All** buttons per profile.
- Live count badge on the ⚙ button shows total selected payload count.
- Selections persist in memory for the current tab session.

---

## Controls

| Button | Action |
|--------|--------|
| **Start** | Begin replay with selected profiles and parameters |
| **Pause** | Suspend replay (resumes from current position) |
| **Stop** | Abort replay immediately |

---

*See also: [[Payload Profiles]], [[Recording Sessions]]*
