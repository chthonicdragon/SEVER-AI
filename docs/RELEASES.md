# Releases and updates

English · [Русский](RELEASES.ru.md)

**Nothing has been released yet.** There is no installer, update manifest or signing key in this repository. Any file that claims to be a SEVER build today does not come from this project.

This repository will distribute installers and update manifests. It does not contain the application source.

## Channels

| Channel | Version | Where it is published | Who receives it |
| --- | --- | --- | --- |
| Stable | `X.Y.Z` | the latest GitHub release, with `latest.json` | Stable and Preview installations, newer versions only |
| Preview | `X.Y.Z-preview.N` | the `preview` release, marked as a pre-release | Preview installations |

A downgrade is never offered. Preview and Stable share one user profile, so a Preview build can be replaced by the next Stable without losing data.

## What a release contains

* `SEVER_<version>_x64-setup.exe`: the Windows installer.
* `SEVER_<version>_x64-setup.exe.sig`: the update signature. SEVER installs an update only if this signature matches the public key built into the installed copy.
* `latest.json`: version, notes, download address and signature.
* `SHA256SUMS`: checksums of the files above.

The public update key will be published here together with the first release. It has not been generated yet.

## Checking a download

In PowerShell, compare the printed value with the line in `SHA256SUMS`:

```powershell
Get-FileHash .\SEVER_<version>_x64-setup.exe -Algorithm SHA256
```

A matching checksum shows that the file arrived intact. It does not prove who made it. Windows publisher signing (Authenticode) is a separate step that is not in place yet, so SmartScreen may warn about an early build. Release notes will state whether a build is signed.

## Before a release is published

1. The build passes the local test suite and a manual acceptance run on real Windows.
2. Installing over the previous version keeps user data, and a database backup is made before the first start.
3. The package and `latest.json` are verified against the public key.
4. The owner publishes the release by hand.

Release notes follow [this template](RELEASE_NOTES_TEMPLATE.md).

## If an update goes wrong

Before a new version starts for the first time, SEVER copies its database to the `backups` folder inside its data directory and keeps the last three copies. To go back, close SEVER, install the previous package and restore the matching copy.
