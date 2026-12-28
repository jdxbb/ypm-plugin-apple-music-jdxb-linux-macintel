# Apple Music for YesPlayMusic — Linux (x64) & macOS (Intel)

<p>
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel/releases/download/v0.2.5/jdxb.apple-music-0.2.5-linux-macintel.zip"><strong>下载 v0.2.5（Linux x64 / Intel Mac）</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb">主仓库（完整文档）</a> ·
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/issues">问题反馈</a>
</p>

> 本仓库为 [ypm-plugin-apple-music-jdxb](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb) 的 **Linux (x64)** 与 **macOS (Intel)** 专用分发仓库。

## 为什么需要单独仓库？

YesPlayMusic 对单个插件 `.zip` 有 **50 MiB** 体积上限，且自动更新只会拉取仓库最新 Release 中的第一个 `.zip`。为让 **Linux x64** 与 **macOS Intel** 同样内置完整无损 / Hi-Res 引擎并原生支持自动更新，本项目通过两个独立仓库分别分发：

- **macOS（Apple Silicon / M1–M4）& Windows（x64 / ARM64）**：请使用主仓库 `https://github.com/jdxbb/ypm-plugin-apple-music-jdxb`
- **Linux（x64）& macOS（Intel）**：请使用本仓库 `https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel`

## 安装与自动更新

需要 [YesPlayMusic 桌面版](https://github.com/qier222/YesPlayMusic/blob/main/README.zh-CN.md) 3.2.0 或更高版本。

1. 进入 **设置 → 插件 → 安装插件 → 从链接安装**，粘贴本仓库链接：
   ```text
   https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel
   ```
   （也可从 [Releases](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel/releases) 下载 `.zip` 后从本地导入；不建议直接粘贴 `.zip` 网页直链，否则宿主不会检查更新。）
2. 在插件卡片中打开 **自动更新** 开关，后续新版本且未新增权限时会自动跟踪本仓库静默更新，不会串包到其他平台。
3. 进入插件设置开启 **运行本机程序** 并点击 **保存**，然后再点击左侧栏 Apple Music 头像完成登录。

> 如果此前在 Linux x64 或 Intel Mac 上装过主仓库旧版，换用本仓库链接覆盖安装时宿主会提示「不同来源替换」并清空旧配置与登录态，重新开启 **运行本机程序** 并登录一次即可。

## 当前验证状态

- **Linux (x64)**：已完成 Linux x86_64 容器内随包二进制启动冒烟（含强杀防孤儿）与离线自动化测试，**尚未在真实 Linux 桌面宿主机上完成实机播歌验证**；YesPlayMusic Linux 桌面版需要 `libmpv2`（或旧发行版 `libmpv1`）与 `GTK 4.14+`（缺少 WebKitGTK 时插件会自动改用系统浏览器完成无损登录）。
- **macOS (Intel / x64)**：已完成 Rosetta 2 随包二进制启动冒烟与离线自动化测试，**尚未在物理 Intel Mac 上完成实机播歌验证**。
- **Linux (ARM64)**：暂不支持播放。

## 文档、反馈与源码（AGPL-3.0）

- 完整功能说明、截图、双语歌词设置与常见问题见主仓库：[中文 README](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.md) · [English README](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.en.md)
- 提交 Bug 或实机测试反馈请统一到主仓库：[GitHub Issues](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/issues)（欢迎附本地脱敏日志 `files/feedback-log.txt`）
- 本仓库 Release 中的补丁版 `amdl` 与统一 Go 助手 `amhelper` 遵循 **AGPL-3.0** 许可（详见 [LICENSE](LICENSE) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)），对应完整构建源码、补丁与构建脚本均同步维护在主仓库对应版本 tag 的 [`source/`](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/tree/main/source) 目录，产物哈希见每次 Release 附带的 `.build.json`。
