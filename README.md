# Khata 24/7 desktop – downloads

Installers and update files for the Khata 24/7 desktop app. This repository holds no source code.

**Download and install instructions:** https://khata247.com/downloads

## Releases

There is one release per update channel. Each one always holds the newest version for that channel:

| Release (tag) | Who gets it |
|---|---|
| `stable` | Everyone, by default |
| `lts` | Computers set to long-term support by Khata 24/7 |
| `frozen` | Computers that only take updates Khata 24/7 sends them |

Each release has the installers (`.deb`, `.AppImage`; Windows and macOS later), their update signatures (`.sig`) and
`latest.json`, which the app reads to find updates. Updates are signed: the app installs only files signed by Khata 24/7.

Check a download: `sha256sum <file>` and compare it with the fingerprint on the downloads page.

Help: https://khata247.com/contact
