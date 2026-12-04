# Open LIMS

Laboratory information management for testing labs, by
[Luit Valley Technologies](https://luitvalley.in).

## Download

Get the latest installer from the [Releases](https://github.com/LuitValley/openlims-releases/releases/latest) page:

- `Open-LIMS_<version>_x64-setup.exe` for 64-bit Windows 10 or 11
- `Open-LIMS_<version>_arm64-setup.exe` for Windows on ARM, when the release includes it

Open LIMS connects to your lab's Open LIMS workspace, so it needs an internet connection.

## Updates

Open LIMS checks for updates every time it starts. Updates are mandatory: when a new version is
released, it must be installed before anyone can sign in, so every lab runs the same version. If
the update service can't be reached, the app keeps working for up to 72 hours after its last
successful check.

Every update is signed, and the app refuses any installer that isn't. Installed apps read
`https://luitvalley.in/openlims-releases/latest.json`, which points to the newest release here.

## Support

Email support@luitvalley.in.

---

This repository only hosts installers. The source code is private.
