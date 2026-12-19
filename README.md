# Simple Live（个人自编译分支 · 非官方）

> ⚠️ 这是个人 fork，**与原作者 xiaoyaocz 无关**，不代表官方发布。
> 上游仓库：[xiaoyaocz/dart_simple_live](https://github.com/xiaoyaocz/dart_simple_live)

简简单单的看直播（虎牙 / 斗鱼 / 哔哩哔哩 / 抖音）。

## 这个 fork 做了什么

- **不修改任何程序源码**，仅新增 GitHub Actions 构建脚本，方便自己出全平台安装包；
- 构建基于上游 `dev` 分支最新代码（当前对应 `1.11.7+11107` / TV `1.6.6+10606`，上游提交 `bccd2ba`）；
- Android / Android TV 使用个人固定 keystore 签名，**与官方签名不同**。

## 下载与安装

到本仓库的 [Releases](../../releases) 下载，各包说明：

| 文件 | 平台 | 说明 |
|---|---|---|
| `android-app-*.apk` | Android 手机 | `arm64-v8a` 适用于绝大多数手机，`armeabi-v7a` 为旧 32 位设备，`x86_64` 供模拟器 |
| `android-tv-*.apk` | Android TV | 电视 / 盒子选 `arm64-v8a` 即可 |
| `windows-desktop-*.zip` | Windows | 解压后运行 `simple_live_app.exe`，需保留整个文件夹 |
| `macos-*.zip` | macOS | Intel (x86_64) 版，Apple Silicon 需 Rosetta 2；未签名，首次打开请右键「打开」，或终端执行 `xattr -dr com.apple.quarantine "Simple Live.app"` |
| `ios-*.ipa` | iOS | **未签名**，需用 Sideloadly / AltStore 等工具自行重签后安装 |

**关于升级：** 之前装的是作者签名版的话，首次切换**必须先卸载旧版**（签名不同无法覆盖）。卸载前请在旧版里用「设置 → 同步 → WebDAV」备份数据，装好新版后登录同一 WebDAV 恢复（关注、标签、历史、屏蔽词、B 站账号、设置）。之后本仓库 Release 的新版本可直接覆盖安装，数据保留。

## 自己构建

在 Actions 里手动运行 `build-fork`，可一次产出 Android / Android TV / Windows / iOS（未签名）/ macOS 五个平台的包。

## 已知问题

- 抖音直播可能报「连接服务器失败，请稍后再试(444)」，属抖音侧风控导致，**上游 dev 最新代码同样存在**，不是本仓库构建问题。
- 其他功能问题请先对照上游是否同样存在，并反馈到[上游仓库](https://github.com/xiaoyaocz/dart_simple_live/issues)；本 fork 不保证修复。

## 许可与声明

本项目基于 [GPL-3.0](LICENSE) 开源，版权归原作者 xiaoyaocz 及贡献者所有。软件仅供学习交流、科研等非商业用途，**严禁商用**；使用本软件产生的任何后果由使用者自行承担，不提供任何担保。如本仓库内容侵犯了任何合法权益，请联系删除。
