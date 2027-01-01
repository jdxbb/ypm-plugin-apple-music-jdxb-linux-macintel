# Apple Music for YesPlayMusic — Linux (x64) & macOS (Intel)

<p>
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel/releases/download/v0.3.0/jdxb.apple-music-0.3.0-linux-macintel.zip"><strong>下载 v0.3.0（Linux x64 / Intel Mac）</strong></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb">主仓库（完整文档）</a> ·
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/USER-GUIDE.md">使用指南</a> ·
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/RELEASE-NOTES-0.3.0.md">v0.3.0 更新说明</a> ·
  <a href="https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/issues">问题反馈</a>
</p>

> 本仓库是 [ypm-plugin-apple-music-jdxb](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb) 的 **Linux (x64)** 与 **macOS (Intel)** 专用分发仓库，内置这两个平台对应的在线无损与 Hi-Res 播放引擎。

## 为什么拆成单独仓库？

YesPlayMusic 对单个插件 `.zip` 有 **50 MiB 体积上限**，且自带的自动更新只会拉取仓库最新 Release 的第一个 `.zip`，不会按操作系统筛选。为了让 **Linux x64** 与 **macOS Intel** 同样开箱即用无损引擎，并且开启自动更新后不会跨平台串包，本项目用两个独立的 GitHub 仓库分别分发：

- **macOS（Apple Silicon / M1–M4）& Windows（x64 / ARM64）**：请使用主仓库 `https://github.com/jdxbb/ypm-plugin-apple-music-jdxb`
- **Linux（x64）& macOS（Intel）**：请使用本仓库 `https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel`

## 安装与自动更新

需要 [YesPlayMusic 桌面版](https://github.com/qier222/YesPlayMusic/blob/main/README.zh-CN.md) 3.2.0 或更高版本，以及有订阅权限的 Apple Music 账号。

1. 在 YesPlayMusic 中进入 **设置 → 插件 → 安装插件 → 从链接安装**，粘贴本仓库地址：
   ```text
   https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel
   ```
   也可以从 [Releases](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb-linux-macintel/releases) 下载 `.zip` 后从本地导入。不要直接粘贴 `.zip` 网页直链，否则宿主不会检查更新。
2. 进入 **设置 → 插件 → Apple Music（jdxb）→ 插件设置**，在 **更新** 中开启 **自动更新**，同时开启 **运行本机程序** 并点击 **保存**。后续新版本如果没有新增权限，宿主会静默跟踪本仓库更新，不会串包到其他平台。
3. 保存权限后，重新打开设置页点 **登录**，或者点击左侧栏头像切到 **Apple Music（jdxb）** 后点 **登录**。AAC 和无损播放都需要这项权限（未保存权限前仅能浏览，无法播歌）。

### 装错了包怎么办？

Linux x64 和 Intel Mac 使用本仓库时不会有任何多余弹窗。如果 Apple Silicon Mac 或 Windows 用户误装了本包，首次使用时会收到平台兼容性提示，直接递上[主仓库](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb)链接：点 **打开 GitHub 页面** 可在浏览器查看，复制主仓库地址回到 **设置 → 插件 → 安装插件 → 从链接安装** 确认替换即可。

跨仓库替换会清空旧设置与登录态，切换完成后重新开启 **运行本机程序** 与 **自动更新**、点击 **保存** 并重新登录即可。两个仓库均未适配的系统或架构只会收到一次兼容性提醒；关闭后切换页面、换账号、重启或同仓更新都不会再反复打扰。

## 当前验证状态

- **Linux (x64)**：已完成 Linux x86_64 容器内随包二进制启动冒烟（含强杀父进程后的 `Pdeathsig` 防孤儿回收）与离线自动化测试，**尚未在真实 Linux 桌面宿主机完成端到端实机播歌验证**。YesPlayMusic Linux 桌面版播放音频需要 `libmpv2`（旧发行版 `libmpv1`）与 `GTK 4.14+`；系统缺少 WebKitGTK 时，无损登录会自动改用默认浏览器完成。
- **macOS (Intel / x64)**：已完成 Rosetta 2 随包二进制启动冒烟与离线自动化测试，**尚未在物理 Intel Mac 上完成实机播歌验证**。
- **Linux (ARM64)**：暂无 ARM64 播放助手，暂不支持播放。

如果你在 Linux x64 桌面或物理 Intel Mac 上试用了本包，欢迎到主仓库反馈实机结果。

## 文档、反馈与源码（AGPL-3.0）

- 完整功能说明、实机截图、双语歌词设置与常见问题见主仓库：[中文 README](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.md) · [English README](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/README.en.md) · [使用指南](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/USER-GUIDE.md) · [v0.3.0 更新说明](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/blob/main/RELEASE-NOTES-0.3.0.md)
- 提交 Bug 或实机反馈请统一到主仓库：[GitHub Issues](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/issues)（可附本地去隐私日志 `files/feedback-log.txt`）
- 本仓库 Release 中的补丁版 `amdl` 与统一 Go 助手 `amhelper` 遵循 **AGPL-3.0** 许可（详见 [LICENSE](LICENSE) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)），完整对应源码、补丁与构建脚本均维护在主仓库对应版本 tag 的 [`source/`](https://github.com/jdxbb/ypm-plugin-apple-music-jdxb/tree/main/source) 目录，产物哈希见每次 Release 附带的 `.build.json`。
