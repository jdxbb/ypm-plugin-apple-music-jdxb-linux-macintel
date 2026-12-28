# Apple Music for YesPlayMusic — Linux (x64) & macOS (Intel)

<p>
  <a href="README.md">简体中文</a> · <strong>English</strong>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel/releases/download/v0.2.5/jdxb.apple-music-0.2.5-linux-macintel.zip"><strong>Download v0.2.5 (Linux x64 / Intel Mac)</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.en.md">Primary Repo (Full Docs)</a> ·
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/issues">Issues</a>
</p>

> This is the dedicated distribution repository of [ypm-plugin-apple-music-jdxb](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.en.md) for **Linux (x64)** and **macOS (Intel)**.

## Why a Separate Repository?

YesPlayMusic caps individual plugin `.zip` packages at **50 MiB**, and its auto-updater always downloads the first `.zip` asset in a repository's latest Release without OS filtering. To give **Linux x64** and **macOS Intel** their own bundled Lossless / Hi-Res engine while keeping native auto-updates working cleanly, this project distributes through two separate GitHub repositories:

- **macOS (Apple Silicon / M1–M4) & Windows (x64 / ARM64)**: use the primary repository `https://github.com/jdxbb/ypm-plugin-apple-music-jdxb`
- **Linux (x64) & macOS (Intel)**: use this repository `https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel`

## Install & Auto-Update

Requires [YesPlayMusic for desktop](https://github.com/qier222/YesPlayMusic/blob/main/README.md) 3.2.0 or later.

1. Open **Settings → Plugins → Install Plugin → Install from Link** and paste this repository URL:
   ```text
   https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel
   ```
   (You can also download the `.zip` from [Releases](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel/releases) and import it locally. Avoid pasting a direct `.zip` download URL, which disables YesPlayMusic's update checks.)
2. Turn on **Auto-update** on the plugin card. Future updates without new permissions will automatically track this repository silently without mixing platform builds.
3. Open Plugin Settings, enable **Run native programs**, and click **Save** before clicking the sidebar Apple Music avatar to sign in.

> If you previously installed the primary repository build on Linux x64 or Intel Mac, switching to this repository URL triggers YesPlayMusic's source-replacement prompt and clears the plugin's old local data/permissions — re-enable **Run native programs** and sign in once.

## Verification Status

- **Linux (x64)**: Bundled `x86_64` binaries (`amhelper-linux-x64` + `amdl-linux-amd64`) passed startup, permission-repair, diagnostic, and `SIGKILL` anti-orphan smoke tests inside a Linux `x86_64` container alongside offline automated suites, **but have not yet been tested end-to-end on a real Linux desktop host**. YesPlayMusic for Linux requires `libmpv2` (or `libmpv1` on older distros) and `GTK 4.14+` (if WebKitGTK is unavailable, the plugin automatically falls back to your default system browser for lossless sign-in).
- **macOS (Intel / x64)**: Bundled `x86_64` binaries passed Rosetta 2 startup smoke tests and offline automated suites, **but have not yet been tested on a physical Intel Mac**.
- **Linux (ARM64)**: Playback is currently unsupported.

## Docs, Issues & Source (AGPL-3.0)

- Full documentation, screenshots, bilingual lyrics setup, and troubleshooting live in the primary repository: [English README](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.en.md) · [简体中文 README](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.md)
- Please open all bug reports and real-device feedback in the primary repository: [GitHub Issues](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/issues) (attaching the local privacy-safe log `files/feedback-log.txt` is very helpful)
- The bundled patched `amdl` and unified Go `amhelper` binaries in this repository's Releases are licensed under **AGPL-3.0** (see [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)). Complete corresponding source code, patches, and build scripts are maintained in the primary repository's [`source/`](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/tree/main/source) directory at the matching version tag, with build hashes recorded in each Release's `.build.json`.
