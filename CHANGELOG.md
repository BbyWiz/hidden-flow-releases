# Changelog

All notable changes to the Hidden Flow Windows desktop app are recorded here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the app follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This log covers the desktop client only. It does not track changes to the
underlying veiledflow.com service, which the app connects to.

## [Unreleased]

## [1.1.0]

First bundled release of the Hidden Flow desktop app for Windows.

### Added

- Native Windows client that serves the Hidden Flow platform in its own window,
  with no browser chrome.
- Bundled interface that starts instantly, without a page load.
- Signed-in session stored in the Windows Credential Manager, kept between
  launches.
- Native menu bar and a system tray icon; closing the window hides the app to
  the tray instead of quitting.
- Windows toast notifications for new alerts and when the nightly screen finishes.
- Keyboard shortcuts: `Ctrl+K` command palette, `Ctrl+L` symbol search, and
  `F5` soft refresh.
- Signed automatic updates that check on launch and ask before installing.
- Per-user installer (`HiddenFlow-Setup.exe`), no administrator rights required.
