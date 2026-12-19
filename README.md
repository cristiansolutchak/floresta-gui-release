# Floresta GUI releases

Signed `florestad` builds that [Floresta GUI](https://github.com/cristiansolutchak) installs automatically. Floresta publishes no prebuilt binaries, so these are built here from the official, PGP-signed source and signed for the app.

Nothing in this repository is a fork or a modified Floresta: every binary is an upstream commit, built unchanged.

## Two channels

| Channel | Read by | Lists |
|---|---|---|
| `florestad/rpc-cookie/` | Floresta GUI 0.0.1-rc.1 and later | florestad **v0.10.0** for macOS arm64/x64, Linux arm64/x64 and Windows x64 |
| `florestad/` | Floresta Desktop 0.0.1-beta | florestad master `3a47993` (reports v0.9.0) for macOS and Linux |

florestad v0.10.0 requires a cookie login on its RPC interface. The beta does not send it, and it ignores the manifest's minimum app version, so v0.10.0 is never listed in `florestad/`: the beta would offer it and then lose contact with the node.

## App updates: app/floresta-gui

`app/floresta-gui/` holds the in-app updates of Floresta GUI itself, read by 0.0.1-rc.1 and later. It lists **0.0.1-rc.2**: the macOS `.zip` (universal) and the Linux `.tar.gz` and `.deb` (arm64 and x64), the same files as the [GitHub release](https://github.com/cristiansolutchak/floresta-gui/releases/tag/v0.0.1-rc.2). The packages sit next to the manifest because the app downloads only from the host it got the manifest from. Windows has no in-app update; Windows users download the new version from the release page.

| Path | What it is |
|---|---|
| `app/floresta-gui/manifest.json` | The signed list of packages (Ed25519 signature over `payload.json`). |
| `app/floresta-gui/payload.json` | The exact bytes that were signed: version, notes, and each package's URL, SHA-256 and size. |
| `app/floresta-gui/SHA256SUMS` | Checksums of the packages. |

The app offers a package only if the manifest is signed by a key in `KEYS`, has not expired, has a serial no older than one already seen, and names a newer version. It installs the package only if the size and SHA-256 match.

## Contents

Each channel folder holds the same kinds of files:

| Path | What it is |
|---|---|
| `florestad/manifest.json` | The signed list of builds the app reads (Ed25519 signature over `payload.json`). |
| `florestad/payload.json` | The exact bytes that were signed: version, upstream commit and ref, and each build's URL, SHA-256, size and minimum OS. |
| `florestad/florestad-v0.9.0-master-3a479935-<os>-<arch>` | The binaries: macOS arm64/x64, Linux arm64/x64. Windows is added after it is built and tested on Windows. |
| `florestad/*.build-info.json` | How each binary was built: Rust version, source archive hash, minimum OS. |
| `florestad/SHA256SUMS` | Checksums of the binaries. |
| `KEYS` | The public keys the app trusts for `manifest.json`. |
| `LICENSE-MIT`, `LICENSE-APACHE` | Floresta's licence (MIT OR Apache-2.0), which covers these binaries. |

## How each binary was made

- Source: [getfloresta/Floresta](https://github.com/getfloresta/Floresta) `master` at commit [`3a47993595d1d865fb6bea6bce5e9818b5a6bd7e`](https://github.com/getfloresta/Floresta/commit/3a47993595d1d865fb6bea6bce5e9818b5a6bd7e) (2026-10-22).
  - The commit's PGP signature is checked against Davidson Souza's key (primary `2C8E0F836FD7DBBBB9E9B2EF89964EC3AB22B2E3`) before building.
  - The commit must be on upstream `master`.
- Why master and not the v0.9.1 tag: master has Swift Sync, which v0.9.1 does not.
  - The v0.9.1 tag was cut on a separate 0.9.x branch, and master never received its version bump. So these binaries report `florestad v0.9.0` although they are newer.
  - The fixes on that branch (Floresta pull requests 930, 942 and 980) are also on master.
  - The manifest says which build it is in `upstreamRef` (`master@3a47993…`), and the app shows "v0.9.0 (master 3a47993)".
- Built from a `git archive` export with `cargo build --release --locked -p florestad`, Rust 1.95.0: macOS natively (minimum macOS 11.0), Linux in Debian 12 containers (glibc 2.34 or newer). The macOS arm64 build was reproduced byte for byte.
- Before listing, each binary must have the expected architecture, only system libraries, and `--version` printing exactly `florestad v0.9.0`.

The build scripts are in the Floresta GUI repository: `tool/release/build_florestad_artifact.sh` (with `FLORESTA_MASTER_COMMIT`) and `tool/release/build_florestad_linux_in_container.sh`.

The previous release (v0.9.1, serial 2026102701) is in this repository's history.

### florestad/rpc-cookie: v0.10.0

- Source: the [getfloresta/Floresta](https://github.com/getfloresta/Floresta) tag `v0.10.0`, commit [`cff054c5d5eca0d703198ca5f3007c9edc7af664`](https://github.com/getfloresta/Floresta/commit/cff054c5d5eca0d703198ca5f3007c9edc7af664).
  - The tag's PGP signature is checked against Christian Guimaraes's key (primary `FD5F4F7E945FCB150B131ADB421710D4F343B287`), who signed the release.
- Built from a `git archive` export with `cargo build --release --locked -p florestad`, Rust 1.95.0:
  - macOS natively (minimum macOS 11.0);
  - Linux in Debian 12 containers (glibc 2.34 or newer), built twice with byte-identical results;
  - Windows on GitHub's `windows-2025` runner with Visual Studio 2022 and a static C runtime (minimum Windows 10). Its imports are Windows system DLLs only.
- The Windows build is not yet tested by installing it from the app on a real Windows computer.
- The manifest requires Floresta GUI 0.0.1-rc.1 or later (`minAppVersion`).

## How the app checks them

Floresta GUI downloads `florestad/manifest.json` and accepts it only if all of these hold:
- it is signed by a key in `KEYS`;
- it has not expired;
- its serial is not older than one already seen.

It then downloads the build for the computer it runs on. That build must:
- match the manifest's size and SHA-256;
- run and report the manifest's version.

Only then is it installed.

To check a download yourself:

```bash
cd florestad/rpc-cookie && shasum -a 256 -c SHA256SUMS
```

## Expiry

Each `manifest.json` expires 180 days after signing (`florestad/`: 2027-05-12; `florestad/rpc-cookie/`: 2027-06-16; `app/floresta-gui/`: 2027-06-17). The app refuses an expired manifest, so a new one must be signed before then, even with no new binaries.
