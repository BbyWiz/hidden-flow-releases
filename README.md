# Hidden Flow for Windows — Releases

Installers and update manifests for the Hidden Flow desktop app.
The application source is private; this repository only distributes builds.

**Download:** https://veiledflow.com/download/windows
(or grab `HiddenFlow-Setup.exe` from the [latest release](https://github.com/BbyWiz/hidden-flow-releases/releases/latest)).

## What Hidden Flow is

Hidden Flow is a stock screening and analysis platform with a Bloomberg-terminal
style interface. It runs a nightly technical and fundamental screen across a
large equity universe and surfaces the results as ranked watchlists. Alongside
the screens it tracks congressional trades, off-exchange (dark pool) activity,
supply-chain relationships between companies, and news catalysts, and produces
AI conviction picks from that combined signal. The desktop app is a native
Windows client for the same service that runs at veiledflow.com.

## Install

1. Run `HiddenFlow-Setup.exe`. It installs per-user — no administrator rights needed.
2. On first run Windows may show **"Windows protected your PC"** because the
   installer is not yet code-signed. Click **More info → Run anyway**.
3. Sign in with your veiledflow.com account.

Requires Windows 10/11 64-bit with WebView2 (preinstalled on Windows 11).

## What the desktop app adds over the website

The desktop app serves the same platform in a native shell. Compared with the
browser, it adds:

- A native window with no browser chrome — no address bar, tabs, or toolbars.
- Instant startup: the interface is bundled with the app and opens without a
  page load.
- Your signed-in session is kept in the Windows Credential Manager, so you stay
  logged in between launches without re-entering credentials.
- A native menu bar and a system tray icon. Closing the window hides the app to
  the tray rather than quitting it; reopen it from the tray.
- Windows toast notifications for new alerts and when the nightly screen finishes.
- Keyboard shortcuts: `Ctrl+K` opens the command palette, `Ctrl+L` opens symbol
  search, and `F5` triggers a soft refresh.
- Signed automatic updates that ask before installing (see below).

## Updates

The app checks this repository's latest release when it starts and asks before
installing — it never restarts on its own. Update packages are signed; the app
verifies the signature before applying anything.

## FAQ

**Is it free?**
Yes. It uses the same account as the website; there is no separate purchase or
subscription for the desktop app.

**Why does Windows warn me when I run the installer?**
The installer is not yet code-signed. It is built by continuous integration, not
by hand, and the "Windows protected your PC" SmartScreen prompt appears for any
unsigned installer. Choose **More info → Run anyway** to continue.

**Does it work offline?**
The interface opens instantly and recently loaded screens are shown from cache,
so you can still browse what you last saw. Live data — quotes, fresh screens,
alerts — requires an internet connection.

**How do I uninstall it?**
Windows **Settings → Apps**, find Hidden Flow, and choose Uninstall. It is a
per-user install, so no administrator rights are needed to remove it.

**Where is my login stored?**
In the Windows Credential Manager, under your Windows user account. Removing the
app or signing out clears it.

## Privacy

The app communicates only with veiledflow.com and, for update checks, with this
GitHub repository.

## Reporting a problem

Open an issue here with your app version (Help → About) and what you saw.
