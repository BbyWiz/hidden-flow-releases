# Hidden Flow for Windows — Releases

Installers and update manifests for the Hidden Flow desktop app.
The application source is private; this repository only distributes builds.

**Download:** https://veiledflow.com/download/windows
(or grab `HiddenFlow-Setup.exe` from the [latest release](https://github.com/BbyWiz/hidden-flow-releases/releases/latest)).

## Install

1. Run `HiddenFlow-Setup.exe`. It installs per-user — no administrator rights needed.
2. On first run Windows may show **"Windows protected your PC"** because the
   installer is not yet code-signed. Click **More info → Run anyway**.
3. Sign in with your veiledflow.com account.

Requires Windows 10/11 64-bit with WebView2 (preinstalled on Windows 11).

## Updates

The app checks this repository's latest release when it starts and asks before
installing — it never restarts on its own. Update packages are signed; the app
verifies the signature before applying anything.

## Reporting a problem

Open an issue here with your app version (Help → About) and what you saw.
