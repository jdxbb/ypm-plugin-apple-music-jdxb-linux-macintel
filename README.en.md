# Apple Music for YesPlayMusic — Linux (x64) & macOS (Intel)

<p>
  <a href="README.md">简体中文</a> · <strong>English</strong>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel/releases/download/v0.3.0/jdxb.apple-music-0.3.0-linux-macintel.zip"><strong>Download v0.3.0 (Linux x64 / Intel Mac)</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.en.md">Primary Repo (Full Docs)</a> ·
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/USER-GUIDE.en.md">User Guide</a> ·
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/RELEASE-NOTES-0.3.0.en.md">v0.3.0 Release Notes</a> ·
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/issues">Issues</a>
</p>

> Dedicated distribution repository of [ypm-plugin-apple-music-jdxb](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.en.md) for **Linux (x64)** and **macOS (Intel)**, bundling the online Lossless and Hi-Res playback engine for both platforms.

## Why a Separate Repository?

YesPlayMusic caps individual plugin `.zip` packages at **50 MiB**, and its auto-updater always downloads the first `.zip` in a repository’s latest Release without OS filtering. Distributing through two separate GitHub repositories gives **Linux x64** and **macOS Intel** their own bundled lossless engine while keeping native auto-updates locked to the right platform build:

- **macOS (Apple Silicon / M1–M4) & Windows (x64 / ARM64)**: use the primary repository `https://github.com/jdxbb/ypm-plugin-apple-music-jdxb`
- **Linux (x64) & macOS (Intel)**: use this repository `https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel`

## Install & Auto-Update

Requires [YesPlayMusic for desktop](https://github.com/qier222/YesPlayMusic/blob/main/README.md) 3.2.0 or later and an active Apple Music subscription.

1. Open **Settings → Plugins → Install Plugin → Install from Link** and paste this repository URL:
   ```text
   https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel
   ```
   You can also download the `.zip` from [Releases](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel/releases) and import it locally. Avoid pasting a direct `.zip` webpage URL, which disables YesPlayMusic’s update checks.
2. Open **Settings → Plugins → Apple Music (jdxb) → Plugin Settings**, turn on **Update Automatically** under **Updates**, enable **Run local programs**, and click **Save**. Future releases that do not request new permissions update silently from this repository without mixing platform builds.
3. After saving, either reopen Plugin Settings and click **Sign In**, or click the sidebar avatar, switch to **Apple Music (jdxb)**, and click **Sign In**. Both AAC and lossless playback depend on this permission (without saving it first, you can browse but cannot play audio).

### Installed the wrong package?

Linux x64 and Intel Mac users see no extra prompt when using this repository. If an Apple Silicon Mac or Windows user installs this package by mistake, a first-use dialog shows the [primary repository](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb) link: **Open GitHub page** opens it in your browser, and pasting that URL into **Settings → Plugins → Install Plugin → Install from Link** replaces the package cleanly.

Switching repositories resets plugin settings and signs you out, so re-enable **Run local programs** and **Update Automatically**, click **Save**, and sign in again afterward. Systems unsupported by both packages see a one-time compatibility warning; once dismissed, it stays dismissed across pages, accounts, restarts, and updates from this repository.

## Verification Status

- **Linux (x64)**: Bundled `x86_64` binaries (`amhelper-linux-x64` + `amdl-linux-amd64`) passed startup, permission-repair, diagnostic, and `SIGKILL` anti-orphan (`Pdeathsig`) smoke tests inside a Linux `x86_64` container alongside offline automated suites, **but have not yet been tested end-to-end on a real Linux desktop host**. YesPlayMusic for Linux requires `libmpv2` (or `libmpv1` on older distros) and `GTK 4.14+`; if WebKitGTK is unavailable, lossless sign-in falls back to your default system browser automatically.
- **macOS (Intel / x64)**: Bundled `x86_64` binaries passed Rosetta 2 startup smoke tests and offline automated suites, **but have not yet been tested on a physical Intel Mac**.
- **Linux (ARM64)**: No ARM64 helper binary yet; playback is unsupported.

Real-device reports on Linux x64 desktops or physical Intel Macs are very welcome in the primary repository’s issue tracker.

## Docs, Issues & Source (AGPL-3.0)

- Full documentation, screenshots, bilingual lyrics setup, and troubleshooting live in the primary repository: [English README](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.en.md) · [简体中文 README](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.md) · [User Guide](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/USER-GUIDE.en.md) · [v0.3.0 Release Notes](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/RELEASE-NOTES-0.3.0.en.md)
- Please file bug reports and hardware feedback in the primary repository: [GitHub Issues](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/issues) (attaching the local privacy-safe log `files/feedback-log.txt` is very helpful)
- The bundled patched `amdl` and unified Go `amhelper` binaries in this repository’s Releases are licensed under **AGPL-3.0** (see [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)). Complete corresponding source code, patches, and build scripts are maintained in the primary repository’s [`source/`](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/tree/main/source) directory at the matching version tag, with build hashes recorded in each Release’s `.build.json`.
