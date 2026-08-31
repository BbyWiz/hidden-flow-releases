# CLAUDE.md — hidden-flow-releases

> Read this before doing anything in this repository.

## What this repo is

The **public distribution channel** for the Hidden Flow Windows desktop app,
and nothing else. It exists because the source repository (`BbyWiz/Hidden_Flow`)
is private, and a GitHub Release inherits its repo's visibility — so releases
had to live somewhere public for two things to work:

1. `https://veiledflow.com/download/windows` → 302 →
   `https://github.com/BbyWiz/hidden-flow-releases/releases/latest/download/HiddenFlow-Setup.exe`
2. The installed app's auto-updater, which fetches
   `.../releases/latest/download/latest.json` **unauthenticated** on every launch.

This repo is **PUBLIC**. Assume every byte in it is visible to the whole internet.

## What must NEVER be committed here

- Application source code of any kind (client, server, Python, Rust).
- `.env` files, API keys, tokens, the updater private key, or anything from
  the private repo's `server/data/`, `server/docs/`, or `laboratory/`.
- Installer binaries pushed by hand. Releases are produced by CI only (below).

If a task asks you to put any of the above here, stop and say why you won't.

## How a release actually happens (do not replicate this by hand)

1. In the **private** repo, on branch `windows-desktop`, a maintainer pushes a
   tag matching `v*.*.*` (e.g. `v1.1.0`). The tag must match `version` in
   `desktop/src-tauri/tauri.conf.json`.
2. `.github/workflows/desktop.yml` **in the private repo** builds the Tauri
   app on `windows-latest`, signs the updater artifacts with the
   `TAURI_SIGNING_PRIVATE_KEY` secret, and publishes a Release **into this
   repo** using `RELEASES_TOKEN` (a fine-grained PAT scoped to Contents:
   read+write on this repo only).
3. Each Release carries exactly:
   - `Hidden Flow_<version>_x64-setup.exe` — the NSIS installer (versioned name)
   - `HiddenFlow-Setup.exe` — byte-identical copy with a stable name, so
     `/releases/latest/download/HiddenFlow-Setup.exe` survives version bumps
   - `Hidden Flow_<version>_x64-setup.exe.sig` — minisign signature
   - `latest.json` — the Tauri updater manifest (version, pub_date, url, signature)

There is no workflow file in this repo and there should not be one — CI
lives next to the source.

## What you CAN do here

- Edit `README.md` (install instructions, screenshots, FAQ).
- Edit Release notes/descriptions after CI publishes them.
- Add a `CHANGELOG.md` or docs that contain no source and no secrets.
- Delete a broken Release (the updater always reads `latest`, so deleting the
  newest one makes installed apps fall back to the previous release).

## Invariants that break users if violated

- Never rename or remove `HiddenFlow-Setup.exe` or `latest.json` from the
  latest Release — the website redirect and every installed app depend on
  those exact names.
- Never publish a Release whose `latest.json` was signed with a different
  keypair. Installed apps verify against the public key baked into them
  (`plugins.updater.pubkey` in the private repo's `tauri.conf.json`); a
  mismatched signature is silently rejected and nobody updates.
- Version numbers only go up. The updater compares semver and ignores
  anything ≤ the installed version.

## Where to go for the actual code

`BbyWiz/Hidden_Flow` (private). Its `CLAUDE.md` is the source of truth for
architecture; its `desktop/` directory holds the Tauri shell.
