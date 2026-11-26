# Sahra Hub releases

Public update feed and downloads for **Sahra Hub**, the app that installs and updates every
Sahra app. Built files only; no source code or keys here.

- Download: `installers/SahraHub-Setup-<version>.exe` (per-user install, no admin prompt).
- `update.json` → `windows`: version, build, notes, force/minBuild and the installer with its
  Ed25519 signature. The Hub checks the signature before it runs any update.
- Publish: `python3 publish.py <setup.exe> --version X.Y.Z --build N --notes "…" --key ../sahra-hub/signing/update-key.pem`

## How apps appear in the Hub
The Hub lists every public repo on github.com/moraxdev whose name ends in `-releases` or
`_releases` (except this one) and reads its `update.json` (or `latest.json`). A new app shows
up by itself. Optional `hub.json` in an app's releases repo:

```json
{ "name": "Sahra Something", "description": "One line.", "exe": "sahra-something.exe",
  "publicKey": "<ed25519 public key hex>", "displayName": "Sahra Something", "color": "pink", "hidden": false }
```
`exe` lets the Hub see when the app is open; `displayName` must match the name the installer
writes to Windows' Installed apps. The Hub only installs Windows builds that have an installer
(`installer` / `setup` entry, or a file named *Setup*.exe) and a signature or sha256.
