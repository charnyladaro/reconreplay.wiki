# FAQ and Troubleshooting

---

## Installation Issues

### App won't open after install
Right-click the shortcut and select **Run as Administrator** on first launch. This is required to install the mitmproxy CA certificate into the Windows Certificate Store. Subsequent launches do not need admin rights.

### Windows SmartScreen blocks the installer
Click **More info** → **Run anyway**. The app is not code-signed yet. The binary is safe — only download from the [official releases page](https://github.com/charnyladaro/reconreplay/releases/tag/Reconreplayv2.0.0).

### Antivirus quarantines `backend.exe`
The bundled `backend.exe` may be flagged because it bundles mitmproxy (a proxy tool) and Playwright. Add an exclusion for the ReconReplay installation folder in Windows Defender or your AV software, then relaunch.

---

## Login Issues

### "Failed to fetch" on login
- Check your internet connection.
- ReconReplay requires access to `supabase.co` for authentication.
- Corporate firewalls or VPNs may block this. Try disabling them temporarily.
- If the issue persists, check the Supabase credentials in `config/default_config.json`.

### Login window keeps appearing / session not saved
The encrypted session file at `%AppData%\ReconReplay\rr_session.enc` may be corrupt or missing. Delete it and log in again.

---

## Backend / Proxy Issues

### Backend status dot stays red (disconnected)
The Python backend failed to start. Causes:
1. `backend.exe` was quarantined by antivirus — add an AV exclusion and relaunch.
2. Port 65432 is in use — kill the process occupying it or restart your computer.
3. Check Windows Event Viewer → Application for error details.

### "mitmdump exited immediately (code 1)"
Port `8888` is already in use by another application (commonly Burp Suite).
**Fix:** Change `proxy_port` in `config/default_config.json` to a free port (e.g. `9090`), then restart the app.

### Proxy starts but HTTPS interception isn't working
The mitmproxy CA certificate was not installed. Run the app as Administrator once to allow the certificate installation, then restart.

### Browser launches but shows "Your connection is not private"
The mitmproxy CA certificate is not trusted. Either:
1. The certificate was not installed (see above).
2. The certificate was installed but the browser is using a different certificate store. Click **Advanced → Proceed** in Chromium for the first request, or reinstall the certificate.

---

## Recording Issues

### Request count stays at 0 during recording
The browser is not routing traffic through the proxy.
- Ensure the Windows system proxy is set to `127.0.0.1:8888` (ReconReplay does this automatically).
- If the browser had already launched before recording started, restart the recording session.

### Recording session won't start
- The proxy port may be in use. Check `proxy_port` in `config/default_config.json`.
- Make sure no other ReconReplay recording is already active (only one session can record at a time).

### HTTPS sites show no traffic
The mitmproxy CA certificate is not installed. See "HTTPS interception not working" above.

---

## Replay Issues

### Replay starts but no findings appear on obvious vulnerabilities
1. **Check `accept-encoding`:** ReconReplay strips this header automatically. If you're testing a proxy that re-adds it, responses may be gzip-compressed and detection will fail.
2. **Try HTTP Replay mode** instead of Visual Replay — it's more reliable for pure HTTP testing.
3. **Check your scope settings** — out-of-scope requests are skipped during replay.
4. **Verify the parameter is selected** — expand the request row in the Replay tab and check the parameter checkbox.

### Visual Replay can't find a form field
The DOM selector failed to locate the element. Causes:
- The app uses a dynamic UI that changes element IDs between sessions.
- A modal or overlay is blocking the field.

**Fix:** Try switching to **HTTP Replay** mode, which bypasses the browser UI entirely and injects at the network level.

### Replay is very slow
Switch to **Fast** speed mode (100ms delay) in the config bar. For internal targets with no WAF, Fast mode is safe.

### Replay paused and won't resume
Click **Stop** then restart the replay. Pausing is designed for temporary halts; long pauses may cause the session to time out.

---

## Analysis View Issues

### Request list is empty after recording
- Click **⟳ Refresh** in the Analysis toolbar.
- Ensure you've selected the correct session in the session selector dropdown.
- Verify the recording completed successfully (no error messages during Stop Recording).

### Parameters panel shows nothing
- Parameter extraction runs on response bodies. If responses were empty or binary (images, fonts), no parameters will appear.
- Try filtering to show only HTML/API requests using the resource type filter.

---

## Report Issues

### Export button is disabled
Select a session from the session dropdown first. The button activates once session data is loaded.

### Report file not found after export
The report is saved to the `reports/` folder in the installation directory by default. Check there, or use the **Choose…** folder picker to set a custom location you'll remember.

### False positive I unmarked is still showing in the report
Click **⟳ Refresh** in the Report tab to reload the session summary from the database.

---

## Frequently Asked Questions

### Does pentest data ever leave my machine?
**No.** All captured requests, parameters, findings, and reports are stored in local SQLite databases. Only authentication (login) communicates with an external server (Supabase). Your pentest data never leaves your machine.

### Can I use ReconReplay alongside Burp Suite?
Yes — but not on the same proxy port. Burp Suite defaults to port 8080, ReconReplay defaults to 8888. If you've changed Burp's port or are running multiple tools, set ReconReplay's `proxy_port` in `config/default_config.json` to any free port.

### Can I import sessions from Burp Suite?
Not currently. ReconReplay uses its own SQLite session format. Sessions must be recorded within ReconReplay.

### Is Visual Replay better than HTTP Replay?
It depends on the target:
- **HTTP Replay** is faster and more reliable for standard API endpoints and server-side vulnerabilities (SQLi, path traversal, command injection).
- **Visual Replay** is better for JavaScript-heavy apps, single-page applications, and DOM-based XSS where a real browser is needed to trigger vulnerability conditions.

### How do I add my own payloads?
Edit the JSON files in `python/payloads/` inside the installation directory. Each file is a plain JSON array of strings. Changes take effect on the next app launch. You can also add custom payloads temporarily via the **Custom Payloads** button in the Replay tab.

### What does "Confirmed XSS" mean vs "Reflected XSS"?
- **Reflected XSS** — the payload string was found in the response body, indicating the injection point reflects back into the page. It's likely exploitable but not 100% confirmed.
- **Confirmed XSS** — the XSS payload actually executed in the browser. In Visual Replay, ReconReplay catches the `alert()` / `confirm()` / `prompt()` dialog triggered by the payload. This is a definitive confirmation.

### Can I run ReconReplay on Linux or macOS?
The current release targets **Windows 10/11 (64-bit)** only. The architecture supports cross-platform in theory (Electron + Python are both cross-platform), but the CA certificate installer and system proxy management currently use Windows-specific APIs.

---

*See also: [[Installation]], [[Getting Started]]*
