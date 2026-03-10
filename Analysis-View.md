# Analysis View

The Analysis view lets you inspect every captured request, its response, extracted parameters, and passive findings — before committing to active replay.

---

## Layout

The Analysis view uses a **three-pane layout** with draggable dividers for resizing.

```
┌──────────────────┬──────────────────────────┬────────────────────┐
│  Request List    │  Request / Response       │  Parameters        │
│                  │  Detail                   │  / Findings        │
│  GET /login 200  │  ── Request tab ──        │  hidden_field:     │
│  POST /auth  302 │  POST /auth HTTP/1.1      │    csrf_token      │
│  GET /dash  200  │  Host: example.com        │                    │
│  …               │  ── Response tab ──       │  Passive Finding:  │
│                  │  302 Found                │  Missing HSTS      │
└──────────────────┴──────────────────────────┴────────────────────┘
```

---

## Left Pane — Request List

Displays all captured HTTP requests as a scrollable table.

| Column | Description |
|--------|-------------|
| **Method** | Color-coded badge: GET (green), POST (yellow), PUT (orange), DELETE (red) |
| **URL** | Full URL (truncated for display) |
| **Status** | HTTP response status code, color-coded |
| **Time** | Response round-trip time in milliseconds |
| **Timestamp** | When the request occurred during recording |

Click any row to populate the middle and right panes with that request's data.

### Toolbar Controls

| Control | Purpose |
|---------|---------|
| **Session selector** | Switch between recorded sessions |
| **⟳ Refresh** | Reload request list from the database |
| **Scope filter toggle** | Hide/show out-of-scope requests based on the scope config in Setup |

### Scope Filtering

- Requests matching out-of-scope paths are visually marked.
- When **Filter out-of-scope** is enabled in Setup, they are hidden entirely.
- All requests are **always saved to the database** regardless of scope — filtering is display-only.

---

## Middle Pane — Request / Response Detail

Two sub-tabs:

### Request Tab
- HTTP method, URL, protocol version
- All request headers
- Request body (form data, JSON, raw)

### Response Tab
- HTTP status code and reason phrase
- All response headers
- Response body (displayed in a scrollable monospace block)

---

## Right Pane — Parameters / Findings

Two sub-tabs:

### Parameters Tab

Shows all parameters extracted from the **response** of the selected request.

| Type | Description | Example |
|------|-------------|---------|
| `hidden_field` | HTML `<input type="hidden">` | `csrf_token = abc123` |
| `js_var` | JavaScript variable assignments | `var userId = 42` |
| `comment` | HTML or JavaScript comment content | `<!-- admin at /admin?id= -->` |
| `api_endpoint` | API endpoint patterns | `URLSearchParams.get("id")` |
| `url_param` | URL query string parameters | `?page=1&sort=asc` |

These parameters appear as candidates for injection in the Replay tab.

### Findings Tab

Shows passive findings detected on the **response** of the selected request during recording.

Each finding card shows:
- Severity badge (color-coded)
- Finding title (e.g. "Missing HSTS Header")
- OWASP category
- Affected endpoint
- Description and remediation
- **Mark as False Positive** button

---

## False Positive Management

Click **Mark as False Positive** on any finding card:

- The finding is immediately struck through in the UI.
- It is excluded from all report exports.
- The flag is saved to SQLite (persists across sessions).
- Click **Unmark False Positive** to reverse it.

> **Tip:** Review passive findings in the Analysis tab before running replay to pre-mark known false positives. This keeps reports clean.

---

## Request Type Filtering

The following resource types can be hidden from the request list to reduce noise. Controlled via the **Setup** tab → Hide Resource Types:

- Images
- Scripts
- Stylesheets
- Fonts
- Media
- Documents
- Source maps

Filtering is display-only — all requests are always saved to the database and available for replay.

---

*See also: [[Recording Sessions]], [[Replay Engine]], [[Report Generator]]*
