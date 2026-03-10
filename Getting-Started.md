# Getting Started

This guide walks you through running your first security test with ReconReplay from install to report.

---

## Prerequisites

- ReconReplay installed and running (see [[Installation]])
- Logged in with a ReconReplay account
- Backend status dot in the topbar is **green**

---

## Step 1 — Create a Project

Projects group related sessions together. Think of a project as one target or engagement.

1. Click the **Projects** tab in the topbar.
2. Click **New Project**.
3. Enter a name (e.g. `DVWA Testing`) and target URL (e.g. `http://dvwa.local/`).
4. Click **Create**.

---

## Step 2 — Configure Scope (Optional)

Inside your project, go to the **Setup** tab.

| Field | Description |
|-------|-------------|
| **Target URL** | The base URL of the application you're testing. |
| **In-scope paths** | Paths to include (e.g. `/app/`, `/api/`). Leave empty for all paths. |
| **Out-of-scope paths** | Paths to exclude (e.g. `/logout`, `/static/`). |
| **Filter out-of-scope** | When ON: hides out-of-scope requests. All requests are always saved to DB. |
| **Proxy port** | Default `8888`. Change if that port is already in use. |

Click **Save Settings** when done.

---

## Step 3 — Record a Session

1. Go to the **Record** tab inside your project.
2. Enter a **session name** that describes the workflow (e.g. `login-flow`, `checkout-sequence`).
3. Click **Start Recording**.
   - ReconReplay launches a Chromium browser automatically.
   - The Windows system proxy is set to route all traffic through mitmproxy on port 8888.
4. **Browse your target normally** — log in, submit forms, navigate pages.
5. Click **Stop Recording** when done.
   - mitmproxy and the browser are shut down.
   - Session data is finalized in SQLite.

> **Tip:** Record focused, meaningful workflows — not random clicking. Each form submission and navigation step becomes a candidate for payload injection.

---

## Step 4 — Inspect the Captured Traffic

Go to the **Analyze** tab.

- **Left pane:** List of all captured HTTP requests. Click any row to inspect it.
- **Middle pane:** Full request headers and body / response headers and body.
- **Right pane:**
  - **Parameters** — hidden inputs, JavaScript variables, URL query parameters extracted from the page.
  - **Findings** — passive findings detected during recording (missing headers, stack traces, CORS misconfigurations, etc.).

Review findings here and mark any obvious false positives before running replay.

---

## Step 5 — Run Replay

Go to the **Replay** tab.

1. **Select vulnerability profiles** — check the profiles you want to test (e.g. XSS, SQLi).
2. **Select parameters** — expand each request row to choose which parameters to inject into.
3. **Choose speed mode** — Normal (safe), Fast (quick), or Stealth (avoids rate limiting).
4. Click **Start**.

Watch the **Injection Inspector** panel for real-time results. Confirmed findings appear immediately.

---

## Step 6 — Export a Report

Go to the **Report** tab.

1. Select your session from the dropdown.
2. Choose export format: **Markdown**, **HTML**, or **JSON**.
3. Use **Detection Types** filter to include only the vulnerability categories you care about.
4. Optionally click **Choose…** to pick a custom save folder.
5. Click **↓ Export Report**.

The report file is saved and the path is shown below the export button.

---

## What's Next

| I want to… | Go to… |
|-----------|--------|
| Understand detection methods | [[Replay Engine]] |
| See all payload profiles | [[Payload Profiles]] |
| Fix an error | [[FAQ and Troubleshooting]] |
