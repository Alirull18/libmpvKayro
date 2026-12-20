# libmpvKayro

[![Workflow](https://img.shields.io/badge/build-libmpv--lgpl-blue?logo=github-actions)](.github/workflows/libmpv-lgpl.yml)
[![Latest Release](https://img.shields.io/github/v/release/Alirull18/libmpvKayro?label=latest%20release)](https://github.com/Alirull18/libmpvKayro/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4?logo=windows)](https://github.com/Alirull18/libmpvKayro/releases)
[![Scripts License](https://img.shields.io/badge/scripts-MIT-green)](LICENSE)
[![Library License](https://img.shields.io/badge/libmpv-LGPLv2.1%2B%20%2F%20FFmpeg%20LGPLv3%2B-orange)](#license-and-compliance)

Reproducible GitHub Actions build of an **LGPL-only `libmpv-2.dll`** (Windows x86_64) for **KayroTv**, with pinned upstream sources, automated FFmpeg license checks, corresponding source archiving, and per-tree license collection.

> **Important:** The compiled `libmpv-2.dll` is intended to be shipped as a **separate, replaceable dynamic library** alongside `kayro-desktop.exe` with full LGPLv3 and third-party notices and a valid offer for the matching release's corresponding source.

## Table of Contents

- [Latest Verified Release](#latest-verified-release)
- [How It Works](#how-it-works)
- [Usage](#usage)
  - [Workflow Inputs](#workflow-inputs)
- [Patch Stack & Slim Media Profile](#patch-stack--slim-media-profile)
- [Release Artifacts](#release-artifacts)
- [Post-Build Verification Checklist](#post-build-verification-checklist)
- [Reproducibility](#reproducibility)
- [Repository Layout](#repository-layout)
- [License and Compliance](#license-and-compliance)
- [Credits](#credits)

## Latest Verified Release

| Property | Value |
| --- | --- |
| Release tag | [`libmpv-lgpl-2026-12-04-8e5a96fc45-r47385790388`](https://github.com/Alirull18/libmpvKayro/releases/tag/libmpv-lgpl-2026-12-04-8e5a96fc45-r47385790388) |
| Workflow run | [`47385790388`](https://github.com/Alirull18/libmpvKayro/actions/runs/47385790388) (`2026-12-04T17:34:35Z`) |
| mpv commit | `8e5a96fc456c041c7dcfccc19467e439bbeb8aab` (`gpl=false`, `libmpv=true`, `lua=disabled`, `javascript=disabled`) |
| FFmpeg commit | `0e65d4c5e21b8f2d3297851222b1394faa3cb861` (LGPLv3+, no `--enable-gpl` / `--enable-nonfree`) |
| Toolchain | `shinchiro/mpv-winbuild-cmake` @ `51c1dd9cbfc3ca7d8c70898213a0e28d28c7dc63` |
| `libmpv-2.dll` size | `57,819,150` bytes (`55.14` MiB) |
| `libmpv-2.dll` SHA-256 | `71d0dc2f1f58c5755747bf517443ee4215532d3a28ee20fd6789eb7f4092cf79` |
| Package `.7z` SHA-256 | `70096decda15c4d53dfdad63dbf8398135dd71d2152c541ca6ae1ab743da848c` |

## How It Works

The manual workflow [`.github/workflows/libmpv-lgpl.yml`](.github/workflows/libmpv-lgpl.yml) performs:

1. **Checkout toolchain** — Checks out [`shinchiro/mpv-winbuild-cmake`](https://github.com/shinchiro/mpv-winbuild-cmake) at the requested commit.
2. **Apply patches** — Applies `patch/*.patch`, `compile-lgpl-libmpv.patch` (disables GPL/non-free FFmpeg and mpv options), and `patch-after-lgpl/*.patch` (local fixes and the KayroTv slim profile).
3. **Pin sources** — Runs `scripts/pin-sources.sh` to lock every source tree using `sources.lock` (if present) or the latest commit at or before `sources_cutoff` (defaulting to the toolchain commit date). `build.sh` does not run `ninja update`.
4. **Build** — Runs `build.sh` (GCC toolchain, `x86_64`, `libmpv` only) inside `ghcr.io/archlinux/archlinux:base-devel`. Full output is saved as `build-full.log` in the `build-logs` artifact.
5. **Verify FFmpeg license** — Runs `scripts/check-licence.sh` against the actual FFmpeg build-tree configure output. Fails on `--enable-gpl`, `--enable-nonfree`, non-LGPL license output, or missing evidence. An LGPLv3 FFmpeg is marked `lgplv3-not-accepted` unless `accept_lgplv3` is enabled.
6. **Archive provenance & sources** — Writes `BUILD-INFO.txt`, `PACKAGE-CONTENTS.sha256`, `SOURCES.txt`, `host-packages.txt`, `ffmpeg-configure-command.txt`, `ffmpeg-license.txt`, `mpv-meson-options.txt`, split corresponding-source archives (`kayro-libmpv-sources.tar.xz.part-NN`), and `licenses/` (`licenses.tar.gz` plus `MISSING.txt`).
7. **Publish (optional)** — Creates an immutable GitHub Release when `publish` is checked and the license status is accepted. Each run uses a unique tag; existing releases are never overwritten or deleted.

## Usage

Runs are **manual only** (`workflow_dispatch`). Navigate to **Actions → libmpv-lgpl → Run workflow**.

> A cold build downloads and compiles the GCC toolchain plus ~60 libraries and takes several hours (job timeout: 6 hours). Cached runs resume from the saved `build64`, `src_packages`, and `install_rustup` directories.

### Workflow Inputs

| Input | Default | Description |
| --- | --- | --- |
| `toolchain_ref` | `bda10a2816ce9908d419b3f4b564227330457e76` | `shinchiro/mpv-winbuild-cmake` commit or branch (exact commit is always recorded). |
| `sources_cutoff` | `""` | ISO 8601 cutoff date for source pinning. Blank defaults to the toolchain commit date so its patches apply cleanly. |
| `accept_lgplv3` | `false` | Confirms owner acceptance of an LGPLv3 FFmpeg (decisions D14/D36). Required for release publication. |
| `clean_cache` | `false` | Discards restored build caches and builds from scratch. Recommended after removing dependencies in patches. |
| `publish` | `false` | Publishes artifacts as a new immutable GitHub Release. |

## Patch Stack & Slim Media Profile

KayroTv's Windows desktop shell (`apps/desktop`, Rust + GPUI) dynamically loads `libmpv-2.dll` at runtime via `apps/desktop/src/player/mpv.rs`. The slim patches trim unused components (reducing the DLL from ~101 MiB to `55.14` MiB) while preserving playback fidelity.

| Patch | Summary |
| --- | --- |
| `patch/0002-spirv-cross-shaderc-skip-unused-stuff.patch` | Skips unused `spirv-cross` and `shaderc` targets. |
| `compile-lgpl-libmpv.patch` | Disables GPL-only and non-free FFmpeg and mpv options. |
| `patch-after-lgpl/0001-ffmpeg-drop-libvpl.patch` | Drops `libvpl` from FFmpeg. |
| `patch-after-lgpl/0002-curl-drop-http3.patch` | Drops HTTP/3 support from `curl`. |
| `patch-after-lgpl/0003-curl-link-the-OpenSSL-dependencies-last-so-configure.patch` | Adjusts `curl` link order for configure checks. |
| `patch-after-lgpl/0004-slim-libmpv-for-kayrotv.patch` | Switches TLS to Windows SChannel (`--enable-schannel`), removes OpenSSL/libssh, Lua/JS (`luajit`, `mujs`), unused encoders/muxers/devices, and niche libraries. |
| `patch-after-lgpl/0005-drop-more-unused-parts-for-kayrotv.patch` | Removes `sixel`, `subrandr`, FFmpeg's `libplacebo` filter (mpv keeps its own), `cuda-llvm`, `cuvid` (NVDEC stays), and `vaapi`/`libva`. |
| `patch-after-lgpl/0006-ffmpeg-dashdec-return-averror-exit-on-interrupt.patch` | Fixes a 100% CPU spin in `libavformat/dashdec.c` (`dash_read_packet`) by returning `AVERROR_EXIT` when already interrupted. |

- **Kept:** All FFmpeg decoders, demuxers, parsers, bitstream filters, filters, and protocols; `libplacebo`, `shaderc`, `spirv-cross`, Vulkan headers; `d3d11va`, `d3d12va`, `dxva2`, NVDEC, and AMF headers; `dav1d`; `libass` (`freetype`, `fribidi`, `harfbuzz`, `fontconfig`); `libxml2` (DASH); `zimg`; `libsoxr`; `libpng`; `libjpeg`; `libcurl`.
- **TLS:** Uses Windows SChannel in FFmpeg and `curl`. The system certificate store is used; FFmpeg's `tls-ca-file` option has no effect.
- **Note on cached builds:** If `clean_cache` is unchecked after removing a dependency, stale `.pc` files from a prior cache can still be detected (e.g., `sdl2` and `libva` in `2026-12-04`, both permissively licensed). Tick `clean_cache=true` for a fully clean rebuild.

See [`docs/KAYROTV-MEDIA-PROFILE.md`](docs/KAYROTV-MEDIA-PROFILE.md) for the full cross-platform media capability baseline.

## Release Artifacts

Every published release bundles:

- `libmpv-2.dll` and import library `libmpv.dll.a`
- `BUILD-INFO.txt`, `SHA256SUMS.txt`, and `PACKAGE-CONTENTS.sha256`
- `ffmpeg-configure-command.txt`, `ffmpeg-license.txt`, and `mpv-meson-options.txt`
- `SOURCES.txt` and `kayro-libmpv-sources.tar.xz.part-*` (corresponding source for every tree)
- `licenses.tar.gz` (collected license files plus `MISSING.txt`)
- `host-packages.txt` (Arch container package versions)

## Post-Build Verification Checklist

Before shipping a new `libmpv-2.dll` with KayroTv, verify:

- [ ] `PACKAGE-CONTENTS.sha256` matches local `libmpv-2.dll` and `libmpv.dll.a`
- [ ] `ffmpeg-license.txt` reports LGPLv3+ with no `--enable-gpl` / `--enable-nonfree`
- [ ] Playback works for **HLS**, **DASH** (including ClearKey), **MPEG-TS**, **HTTPS** (TLS 1.2/1.3 across CDNs), and **RTMP**
- [ ] Subtitles render properly (**SRT**, **ASS**, **WebVTT**)
- [ ] Screenshots work (`png` / `mjpeg` encoders)
- [ ] Audio filters work (`acompressor`, `equalizer`, `dynaudnorm`, `bass`, `treble`) and `deinterlace=auto`
- [ ] Stopping/reloading an active live DASH stream exits cleanly with no 100% CPU spin

## Reproducibility

Sources are pinned by date (`sources_cutoff`). Rerunning with the same `toolchain_ref` and `sources_cutoff` checks out the same upstream commits unless an upstream rewrites history. For exact commit pinning, copy a release's `SOURCES.txt` to `sources.lock` and commit it.

Not pinned: the Arch Linux container image, its package versions (recorded in `host-packages.txt`), and the Rust toolchain installed via `rustup` (recorded in `BUILD-INFO.txt`). Output binaries are therefore reproducible in source composition rather than byte-for-byte identical.

## Repository Layout

```text
.
├── .github/workflows/libmpv-lgpl.yml   # Manual CI build, license check, and release workflow
├── docs/KAYROTV-MEDIA-PROFILE.md       # Cross-platform codec/protocol/filter baseline
├── patch/                              # Pre-LGPL toolchain patches
├── patch-after-lgpl/                   # Post-LGPL KayroTv slim profile and FFmpeg fixes
├── scripts/
│   ├── archive-sources.sh              # Packages corresponding sources into split tar.xz parts
│   ├── check-licence.sh                # Fails on GPL/non-free or missing FFmpeg license evidence
│   ├── collect-licenses.sh             # Collects license files and writes MISSING.txt
│   └── pin-sources.sh                  # Pins upstream trees by sources.lock or cutoff date
├── build.sh                            # GCC x86_64 libmpv build entrypoint
├── compile-lgpl-libmpv.patch           # Upstream LGPL configure patch
├── LICENSE                             # MIT license for build scripts
└── README.md
```

## License and Compliance

- **Build scripts:** [MIT](LICENSE), derived from [`zhongfly/mpv-winbuild`](https://github.com/zhongfly/mpv-winbuild) (`37b83557ec1cb08a241defc77f60cb151f7b314c`).
- **Compiled library (`libmpv-2.dll`):** Built as **LGPLv2.1+** for `libmpv` with a statically linked **LGPLv3+** FFmpeg (`--enable-version3`, no `--enable-gpl`, no `--enable-nonfree`).
- **Limits of automated checks:** `scripts/check-licence.sh` validates FFmpeg's configure flags and printed license only. It does **not** legally prove that every dependency is LGPL-compatible. Review `SOURCES.txt`, `licenses.tar.gz`, and `MISSING.txt` before any public release.
  - *Note on `2026-12-04` `MISSING.txt` (29 trees):* Manual audit confirmed only 4 trees are linked/used in `libmpv-2.dll`, all LGPLv3-compatible: `libiconv` (LGPL-2.1+), `amf-headers` (MIT), `angle-headers` (BSD-3-Clause), and `nvcodec-headers` (MIT). The remaining 25 are build-time toolchain or unbuilt/unused source trees (including `xvidcore`, which is never built).
- **Distribution requirements:** Ship `libmpv-2.dll` as a separate, user-replaceable file next to the application, include LGPLv3 + third-party notices (`THIRD_PARTY_NOTICES.txt` in KayroTv), and link to the matching GitHub Release for corresponding source.

> *Disclaimer:* Neither upstream nor this repository constitutes legal advice. Verify license compliance with qualified counsel before public commercial distribution.

## Credits

- Build system: [`shinchiro/mpv-winbuild-cmake`](https://github.com/shinchiro/mpv-winbuild-cmake)
- LGPL patch and workflow design: [`zhongfly/mpv-winbuild`](https://github.com/zhongfly/mpv-winbuild) (MIT)
