# Payload Profiles

ReconReplay ships with 11 built-in vulnerability profiles. Each profile is a JSON file in `python/payloads/` containing a list of payload strings plus the detection logic for that vulnerability class.

---

## Enabling Profiles

In the **Replay** tab, check the profiles you want to activate in the **Inject Bar** at the top of the page. You can enable multiple profiles simultaneously — the engine iterates through all selected profiles and their payloads.

Use the **⚙ Payloads** button to open the Payload Picker and select individual payloads within a profile.

---

## Profile Reference

### XSS — Cross-Site Scripting
**File:** `python/payloads/xss.json`

| Property | Detail |
|----------|--------|
| **Detection** | Payload reflection in response body (6 encoding variants: direct, case-insensitive, HTML-decoded, URL-decoded, and combinations). `alert()` / `confirm()` / `prompt()` dialogs caught by `page.on("dialog")` in Visual Replay = **Confirmed XSS**. |
| **Payload types** | Script tags, event handlers (`onerror`, `onload`, `onfocus`), SVG vectors, JS URI schemes (`javascript:`), template literal injections. |
| **Severity** | High |

---

### SQLi — SQL Injection
**File:** `python/payloads/sqli.json`

| Property | Detail |
|----------|--------|
| **Detection** | Three methods: (1) DB error string regex (MySQL, PostgreSQL, MSSQL, Oracle, SQLite error patterns). (2) Time-based: response >4s AND >3× baseline time. (3) Boolean differential: different valid `200` response after ID substitution. |
| **Payload types** | Error-based (quote characters, comment sequences), time-based (`SLEEP()`, `WAITFOR DELAY`), boolean-based blind. |
| **Severity** | Critical |

---

### IDOR — Insecure Direct Object Reference
**File:** `python/payloads/idor.json`

| Property | Detail |
|----------|--------|
| **Detection** | Substitutes adjacent numeric IDs (e.g. ID 5 → 4, 6). Triggers when a valid `200` response is returned with different content — indicating access to another user's resource. |
| **Payload types** | Adjacent numeric IDs, sequential variations, UUID substitutions. |
| **Severity** | High |

---

### OS Command Injection
**File:** `python/payloads/os_cmd.json`

| Property | Detail |
|----------|--------|
| **Detection** | Response body contains command output strings: `ttl=` / `bytes from` (ping), `uid=` / `root:` (id/whoami). Also triggers on response time >9s (sleep commands). |
| **Payload types** | `ping`, `sleep`, `whoami`, `id` with various separators: `;`, `\|`, backtick, `$(...)`. |
| **Severity** | Critical |

---

### Path Traversal
**File:** `python/payloads/path_traversal.json`

| Property | Detail |
|----------|--------|
| **Detection** | Response body contains `/etc/passwd` content pattern or Windows `hosts` file content (`127.0.0.1 localhost`). |
| **Payload types** | `../` sequences, URL-encoded traversal (`%2e%2e%2f`), double-encoded, Windows paths (`..\\`). |
| **Severity** | High |

---

### CRLF Injection
**File:** `python/payloads/crlf.json`

| Property | Detail |
|----------|--------|
| **Detection** | Response headers contain the canary header `X-Audit` injected via `%0d%0a` sequences — confirming HTTP response splitting. |
| **Payload types** | `%0d%0a`, `%0a` carriage return / line feed sequences with injected header: `X-Audit: reconreplay`. |
| **Severity** | Medium |

---

### Open Redirect
**File:** `python/payloads/open_redirect.json`

| Property | Detail |
|----------|--------|
| **Detection** | HTTP `3xx` response with `Location` header pointing to the injected domain (`vulnexample.com`). |
| **Payload types** | Absolute URLs, protocol-relative URLs (`//vulnexample.com`), bypass techniques (`/\vulnexample.com`, URL-encoded slashes). |
| **Severity** | Medium |

---

### Known Vulnerabilities
**File:** `python/payloads/known_vulns.json`

| Property | Detail |
|----------|--------|
| **Detection** | HTTP `500` response triggered by known CVE-specific patterns. |
| **Payload types** | Apache Struts OGNL expressions, Spring Framework SpEL (`#{...}`), Log4Shell (`${jndi:ldap://...}`), Java serialization gadgets. |
| **Severity** | Critical |

---

### Resource Exhaustion
**File:** `python/payloads/resource_exhaustion.json`

| Property | Detail |
|----------|--------|
| **Detection** | HTTP `500` response or request timeout exceeding 10 seconds after large/nested payloads are sent. |
| **Payload types** | Large string payloads, deeply nested JSON/XML structures, ReDoS-triggering regex patterns, billion laughs XML expansion. |
| **Severity** | Medium |

---

### Error Handling
**File:** `python/payloads/error_handling.json`

| Property | Detail |
|----------|--------|
| **Detection** | Response body contains verbose exception strings (class names, file paths, line numbers) that were **absent in the baseline** response. |
| **Payload types** | Type mismatches (string where int expected), null bytes (`%00`), unexpected data formats, boundary values. |
| **Severity** | Medium / Low |

---

### SSRF — Server-Side Request Forgery
**File:** `python/payloads/ssrf.json`

| Property | Detail |
|----------|--------|
| **Detection** | Response body contains internal IP address ranges (`127.x`, `10.x`, `192.168.x`, `169.254.x`), cloud metadata content (`ami-id`, `instance-id`), or unexpected out-of-band indicators. |
| **Payload types** | Internal IP ranges, `localhost` variations, cloud metadata endpoints (`169.254.169.254/latest/meta-data`), IPv6 representations. |
| **Severity** | Critical / High |

---

## Adding Custom Payloads

### Via Payload Picker (in-session)
Click **⚙ Payloads** → **Custom Payloads** in the Replay tab. Payloads added this way are active for the current replay session only.

### Via JSON files (persistent)
Edit the corresponding JSON file in `python/payloads/` directly. Each file is a simple JSON array of strings:

```json
[
  "<script>alert(1)</script>",
  "<img src=x onerror=alert(1)>",
  "YOUR_CUSTOM_PAYLOAD"
]
```

Changes take effect on the next application launch.

---

## Profile Summary Table

| Profile | File | Severity | Injection point |
|---------|------|----------|----------------|
| XSS | `xss.json` | High | Query params, form fields, JSON body |
| SQLi | `sqli.json` | Critical | Query params, form fields, JSON body |
| IDOR | `idor.json` | High | Numeric ID parameters |
| OS Command | `os_cmd.json` | Critical | Any string parameter |
| Path Traversal | `path_traversal.json` | High | File path parameters |
| CRLF | `crlf.json` | Medium | Header-reflected parameters |
| Open Redirect | `open_redirect.json` | Medium | Redirect URL parameters |
| Known Vulns | `known_vulns.json` | Critical | Any string parameter |
| Resource Exhaustion | `resource_exhaustion.json` | Medium | Any string/numeric parameter |
| Error Handling | `error_handling.json` | Medium | Any typed parameter |
| SSRF | `ssrf.json` | Critical | URL parameters, file path parameters |

---

*See also: [[Replay Engine]]*
