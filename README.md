# NEXORA POS — downloads and update feed

Installer downloads for NEXORA POS, the restaurant and café point of sale. This repository holds release assets and the update manifest. It does not contain application source code.

## Download

Stable link, always the newest published release:

```
https://github.com/blalramdane/npos-dl/releases/latest/download/NEXORA-POS-Setup.exe
```

Every release carries two copies of the installer: the versioned file (`NEXORA-POS-<version>-Setup.exe`), kept permanently, and the version-free file (`NEXORA-POS-Setup.exe`) that the link above resolves to. Release rules are in [RELEASING.md](RELEASING.md).

## Update feed

`update/manifest.json` records the intended update-feed contract: version, release tag, file name, size, SHA-256 and MD5, minimum upgradable version, and release notes in Arabic and English.

**Current limitation:** the manifest itself records that, as of the 3.0.7 packaged build, no shipped desktop or backend component reads this file. Do not assume that changing the manifest triggers automatic updates on installed devices. Automatic update behavior must not be considered available until a manifest client is implemented, released, and verified against this feed.

## What never ships here

No customer data, no catalogue prices, no licence keys, no licence generator and no signing material. Builds are checked before they are attached.

## Verifying a download

Verify the installer against the checksum published for the exact release asset you downloaded. Do not compare a newer release's checksum against an older installer.

Windows:

```powershell
Get-FileHash .\NEXORA-POS-Setup.exe -Algorithm SHA256
```

If the checksum does not match, do not run the installer. Download it again.
