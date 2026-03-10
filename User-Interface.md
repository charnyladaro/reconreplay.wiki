# User Interface

Overview of every screen and UI element in ReconReplay.

---

## Login Window

Shown on startup when no valid saved session exists.

- Standalone frameless window (480×640 px).
- Authentication handled via direct Supabase REST API calls — no external SDK.
- The resulting JWT and refresh token are stored encrypted (DPAPI) on disk.
- On subsequent launches with a valid saved session, the login window is skipped entirely.

---

## Application Shell

The outer container that wraps the entire application. It loads once and never navigates away. The central area is an iframe that switches between **Projects** and **Dashboard** views.

### Topbar

| Element | Description |
|---------|-------------|
| **ReconReplay logo** | Clickable — navigates to Dashboard |
| **Projects tab** | Loads the Projects workspace into the central iframe |
| **Dashboard tab** | Loads the Dashboard into the central iframe |
| **Backend status dot** | Green = Python server connected; Red = disconnected |
| **Proxy status dot** | Green = mitmproxy running; Grey = idle |
| **Session status dot** | Green = recording active; Grey = idle |
| **Profile button** | Opens profile popup showing user email and logout option |
| **Window controls** | Minimize, Maximize, Close buttons (top-right) |

---

## Dashboard

Home screen displayed when the app first loads or no project is selected.

| Section | Contents |
|---------|----------|
| **Project cards** | One card per project — name, target URL, session count, last activity. Click to open. |
| **Recent activity** | Timeline of recent sessions and findings across all projects |
| **Severity statistics** | Mini-bar charts showing Critical/High/Medium/Low/Info finding counts |
| **Create project button** | Quick-access to create a new project |

---

## Projects (Pro Tier)

The main testing workspace. Organizes sessions under named projects with a **9-tab layout**.

| Tab | Purpose |
|-----|---------|
| **Overview** | Project summary — target URL, description, session count, total findings by severity, last activity |
| **Setup** | Configure project — name, target URL, scope rules, proxy port, browser path, custom headers |
| **Record** | Start/stop recording sessions. Session name input, live request counter |
| **Sessions** | List all sessions linked to this project. Link/unlink existing sessions |
| **Sequence** | View and manage the recorded UI action sequence for a session |
| **Analyze** | Embeds the full Analysis view for the selected session |
| **Replay** | Embeds the full Replay view for the selected session |
| **Report** | Embeds the full Report view for the selected session |
| **Notes** | Free-form text notes saved per project |

---

## Analysis View

Used after recording to inspect captured traffic before running active tests.

### Three-Pane Layout

Panes are resizable via draggable dividers.

**Left pane — Request list:**
- Method badge (color-coded: GET/POST/PUT/DELETE)
- URL (truncated)
- Response status code
- Response time (ms)
- Timestamp

**Middle pane — Request/Response detail:**
- **Request tab:** Full request headers and body
- **Response tab:** Status code, all response headers, response body

**Right pane — Parameters/Findings:**
- **Parameters tab:** All extracted parameters (hidden inputs, JS vars, URL params, comments)
- **Findings tab:** Passive findings for the selected request (with FP toggle)

### Toolbar
- Session selector dropdown
- ⟳ Refresh button
- Scope filter toggle

---

## Replay View

The primary active testing interface — most feature-dense view in the application.

### Config Bar (top)

| Control | Purpose |
|---------|---------|
| Session selector | Choose which recorded session to replay |
| Speed mode | Normal (500ms) / Fast (100ms) / Stealth (random 1.5–4.0s) |
| Show browser | Toggle visual Playwright replay with visible browser window |
| Load Fields | Fetch request list and parameter checkboxes for selected session |

### Inject Bar

- Eleven vulnerability profile checkboxes: XSS, SQLi, IDOR, OS Command, Path Traversal, CRLF, Open Redirect, Known Vulnerabilities, Resource Exhaustion, Error Handling, SSRF.
- **⚙ Payloads** button — opens Payload Picker modal. Badge shows selected payload count.
- **Custom Payloads** button — add custom payload strings for the current session.

### Request List

- Each captured request shown as a collapsible row.
- Expanding a row reveals per-parameter checkboxes — select exactly which parameters to inject into.
- Parameters grouped by type: URL query params, form body params, JSON body fields.

### Injection Inspector Panel

Live panel updating in real-time during replay:

| Column | Description |
|--------|-------------|
| URL | Target endpoint |
| Parameter | Which parameter was injected |
| Payload | Exact payload string |
| Status | HTTP response status |
| Time | Response time (ms) |
| Result | `CLEAN` or `FINDING` |

### Controls

**Start** / **Pause** / **Stop** — control replay execution.

**Log stream** — scrollable real-time log at the bottom showing each injection attempt and result.

---

## Report View

Preview and export all findings from a session.

### Left Panel — Preview

- **Summary card** — session name, target, request count, parameter count, finding count, severity breakdown.
- **Finding cards** — expandable, organized by source (Passive / Replay), showing all finding details.

### Right Panel — Controls

| Control | Description |
|---------|-------------|
| Session selector | Choose which session to report on |
| Export Format | Markdown / HTML / JSON toggle buttons |
| Severity Filter | Toggle Critical / High / Medium / Low / Info |
| Detection Types | Toggle XSS / SQLi / Redirect / Headers / Auth / Info Exp. / Other |
| Save Folder | **Choose…** opens OS folder dialog. Shows selected path. Defaults to `reports/`. |
| ↓ Export Report | Generates and saves the report file |

---

## Profile Popup

Accessible via the profile button in the topbar.

- Displays authenticated user's email address.
- Shows account creation date and subscription tier.
- **Logout** button clears the encrypted session and returns to the login screen.

---

*See also: [[Getting Started]], [[Recording Sessions]], [[Replay Engine]], [[Report Generator]]*
