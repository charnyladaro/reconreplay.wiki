# Installation

ReconReplay ships as a self-contained Windows installer. No Python, Node.js, or any other runtime required — everything is bundled inside the executable.

---

## System Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **OS** | Windows 10 / Windows 11 (64-bit) | Primary supported platform |
| **RAM** | 4 GB minimum | 8 GB recommended for visual replay with Playwright |
| **Disk** | 600 MB | Includes bundled Chromium browser binary |
| **Internet** | Required for login | Supabase authentication only — no pentest data leaves your machine |

> **Port conflict warning:** ReconReplay's proxy uses port `8888` by default. If Burp Suite or another proxy is already running on that port, change `proxy_port` in `config/default_config.json` before starting a session.

---

## Installation Steps

### 1. Download the Installer
Download **ReconReplay Setup 2.0.0.exe** from the [Releases page](https://github.com/charnyladaro/reconreplay/releases/tag/Reconreplayv2.0.0).

### 2. Run the Installer
Double-click the installer. Choose an installation directory, click **Install**, and wait for it to complete.

> **Note:** Windows SmartScreen may show a warning on first run because the app is unsigned. Click **More info → Run anyway** to proceed.

### 3. Launch ReconReplay
Open ReconReplay from the **Start Menu** or the **desktop shortcut** created by the installer.

### 4. Sign In or Create an Account
The login screen appears on first launch. Enter your email and password to sign in, or click **Create Account** to register for free.

### 5. Accept the CA Certificate Prompt
A UAC dialog will appear asking permission to install the mitmproxy CA certificate into the Windows Certificate Store. Click **Yes** — this is required for HTTPS traffic interception to work.

---

## mitmproxy CA Certificate

To intercept and inspect HTTPS traffic, ReconReplay installs a local mitmproxy CA certificate into the Windows Certificate Store on first launch. This is handled automatically — no manual steps needed.

> **Important:** Only install this certificate on machines you own and control. It allows ReconReplay to decrypt HTTPS traffic on that machine for the purpose of security testing.

---

## First Launch Checklist

After signing in, confirm the following before starting your first session:

1. The **status bar** at the bottom shows *Backend: connected* (green dot).
2. Create a **Project** in the Projects tab to group your sessions.
3. Open the **Projects** tab, select your project, and click **New Session** to begin recording.
4. ReconReplay will launch a Chromium browser automatically — browse your target as normal.

---

## Troubleshooting

### App won't open after install
Right-click the shortcut and select **Run as Administrator** on first launch to ensure the CA certificate can be installed. Subsequent launches do not require admin rights.

### Proxy fails to start
Port `8888` may already be in use (e.g. Burp Suite is running). Change `proxy_port` in `config/default_config.json` inside the installation directory to a free port such as `9090`.

### HTTPS interception not working
The mitmproxy CA certificate may not have been installed. Run the app as Administrator once to allow the certificate to be added to the Windows Certificate Store, then restart the app.

### Login shows "Failed to fetch"
Check your internet connection. ReconReplay requires network access to `supabase.co` for authentication. Corporate firewalls or VPNs may block this — try disabling them temporarily.

### Backend status shows disconnected
The bundled Python backend may have failed to start. Check Windows Defender or your antivirus — it may have quarantined `backend.exe` inside the installation directory. Add an exclusion for the ReconReplay installation folder and relaunch.

---

*See also: [[Getting Started]], [[FAQ and Troubleshooting]]*
