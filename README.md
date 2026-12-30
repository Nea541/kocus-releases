# Kocus releases

Public download mirror for Kocus release packages. The source repository is
[Nea541/Kocus](https://github.com/Nea541/Kocus). This repository holds built
release assets and a small static update index only, and carries no source code.

Kocus is a translation and dictionary reader app. Windows uses the native Rust +
GPUI host, macOS and iOS use SwiftUI, and Android and Web use Compose
presentation.

## Download

Open the [Releases](../../releases) page and pick the asset for your platform.
Anonymous download works. A GitHub account is not necessary.

### Update index

[`Kocus-releases.json`](Kocus-releases.json) is a static file manifest of the
latest 20 stable releases that publish `Kocus-release.json`. Installed Kocus
clients use its compact release entries and verified asset digests to discover
and validate updates without calling GitHub REST API. It contains no source
code, account data or secrets and is refreshed after each release.

### Current desktop release

[Windows 1.1.0.1, build 54](https://github.com/Nea541/kocus-releases/releases/tag/v1.1.0.1) refines the edge of the
selection popover and the dictionary card opened from Translate. The frame
tracks the visible client area as the panel changes size or moves across displays.
[macOS 1.1.0.0, build 53](https://github.com/Nea541/kocus-releases/releases/tag/v1.1.0.0) remains the current Apple silicon release.

| Download | Bytes | SHA-256 |
| --- | ---: | --- |
| [Windows x64 portable ZIP · 1.1.0.1](https://github.com/Nea541/kocus-releases/releases/download/v1.1.0.1/Kocus-1.1.0.1-windows-x64.zip) | 42,106,694 | `e21435c1503664fe4e7e28222473ab20642e2a92b97ca07bd45cbff657d3a763` |
| [Apple silicon DMG · 1.1.0.0](https://github.com/Nea541/kocus-releases/releases/download/v1.1.0.0/Kocus-1.1.0.0-macos-arm64.dmg) | 495,467,504 | `a977e9602949271521698636da56920af456bb900238db939fc484837cbda407` |

[Windows checksums](https://github.com/Nea541/kocus-releases/releases/download/v1.1.0.1/SHA256SUMS) · [macOS checksums](https://github.com/Nea541/kocus-releases/releases/download/v1.1.0.0/SHA256SUMS)

Four-part clients use the static index to find the most recent package for
their platform. GitHub Release `latest` stays on `v1.5.0` for older clients.

### Historical packages

The table below lists the original multi-platform 1.0.0 packages.

| platform | asset | bytes | sha256 |
| --- | --- | --- | --- |
| macOS (Apple silicon) | `Kocus-1.0.0-macos-arm64.dmg` | 634757766 | `33feddd1543de5d5aebc49bad332905f55b359b3c4f9177774f5f46657b84f52` |
| Android (arm64-v8a) | `Kocus-1.0.0-android-arm64.apk` | 539920864 | `183f7f67cd8fb3b7c58766af02ee734e84cee783e919693f455e6246914f07d9` |
| iOS (arm64 device) | `Kocus-1.0.0-ios-arm64.ipa` | 511639201 | `711bb302c6317176a34e74d2914f82e9f8abaf11a877fe18b6ff7c8e5c9b5e7d` |

To download and verify from a terminal:

```sh
curl -LO https://github.com/Nea541/kocus-releases/releases/download/v1.1.0.0/Kocus-1.1.0.0-macos-arm64.dmg
shasum -a 256 Kocus-1.1.0.0-macos-arm64.dmg
```

Compare the printed digest with the current desktop release table. Use `sha256sum` on
Linux and Windows.

## Signing status

No package carries a distribution signature. Each platform needs a different
step before the app runs.

| platform | signature | required step |
| --- | --- | --- |
| macOS | ad hoc, no Developer ID or notarization | Check the DMG digest before opening it. |
| Windows | unsigned portable ZIP | Verify the archive, then extract it. |
| Android | Android debug signature, regenerated on each build | uninstall the previous build first |
| iOS | none | re-sign with your own Apple ID first |

## macOS

The [current desktop release](#current-desktop-release) requires an Apple
silicon Mac running macOS 26 or later. Open the verified disk image and drag
Kocus to Applications. macOS may restrict first launch because the app
uses an ad hoc signature. The native SwiftUI app includes its offline
translation model. Manage MDX and MDD dictionaries in the app.

## Android

arm64-v8a only. Other ABIs ship no Hy-MT2 runtime and report `Unavailable` for
local translation.

The debug signature changes from one release to the next. Uninstall the
previous build before installing this one. A release-signed build will not
overwrite a debug-signed install either.

`versionName` / `versionCode` come from the build configuration (`1.0` / `1`).
They do not follow the release version.

## iOS

arm64 device build only. There is no simulator slice.

The build account holds a free Apple ID only. There is no distribution identity
to sign with, and a free provisioning profile expires after seven days. Re-sign
the IPA with your own Apple ID before installing, in Xcode or with a
sideloading tool. iOS refuses to install an app whose signature it cannot
verify.

Re-sign every Mach-O binary in the bundle, not just `Payload/Kocus.app/Kocus`.
This is a Debug build, so that file is a stub that loads
`Payload/Kocus.app/Kocus.debug.dylib`. The bundle also carries
`__preview.dylib` and `Frameworks/libtranslator-hy-mt2.dylib`.

Local (offline) translation can report `Unavailable` in a re-signed copy.
Before it loads `Payload/Kocus.app/Frameworks/libtranslator-hy-mt2.dylib`, the
app checks that file's size and SHA-256 against `runtime.libraryBytes` and
`runtime.librarySha256` in `Frameworks/runtime.properties`. A signing tool that
rewrites the dylib leaves both values stale, and the check then fails. Online
translation is not affected. To keep local translation, build from source with
your own identity.

## Windows

Download the [current desktop release](#current-desktop-release), verify its
SHA-256 digest, extract the ZIP and run `Kocus/Kocus.exe`. Application data
is stored under `%USERPROFILE%\.kocus`. This portable build is unsigned.
There is no MSI for this version.
