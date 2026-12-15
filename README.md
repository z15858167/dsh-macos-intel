# dsh-macos-intel

把上游 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) 的最新 Release 编译成 **macOS Intel (x64)** 桌面安装包。

本仓库只存一个 workflow，源码在运行时从上游拉取，不做镜像、不改动。

## 触发方式

| 方式 | 时间 / 操作 | 行为 |
|---|---|---|
| 定时 | 每天 22:00（UTC+8） | 检查上游最新的 `dsh-v*` Release，已构建过就跳过，否则编译 |
| 手动 | Actions → **Build Desktop · macOS Intel (x64)** → Run workflow | `release_tag` 留空取最新；填 `dsh-v0.3.0-rc.2` 可补指定版本 |
| Keepalive | 每月 1 日 11:00（UTC+8） | 空提交一次，避免 GitHub 因 60 天无提交自动停用定时任务 |

"已构建"的记录就是本仓库里的 Release tag `desktop-macos-x64-<version>`。**删掉某个 Release 等于要求重建那个版本。**

## 产物

- 文件名：`deepseek-harness-<version>-mac-x64-unsigned.dmg`（约 290MB）
- 架构：`x86_64`，Intel 原生运行，Apple Silicon 走 Rosetta 2
- 最低系统：由随包的 Electron 决定（当前上游 Electron 44 → `13.0`），Release 正文会写明实测值
- 签名：ad-hoc 临时签名，**未使用 Apple Developer ID，未公证**
- 每个 Release 附 `.sha256`，正文里有架构、版本、哈希

## macOS 13 门槛

`LSMinimumSystemVersion` 是 plist 里唯一和系统版本有关的字段，含义是**"至少要多少才能装"**，不是"最多支持到多少"——macOS 没有后者。写 `13.0` 就是"Ventura 及以上都能跑"，在 macOS 14、15 上照样运行。

这个值由上游打包进去的 Electron 决定，**跟 runner 用的是 macOS 26 还是 15 无关**。本仓库在构建最后一步读产物的这个值：

- **不高于 `13.0`**（12.0、11.0、13.0 都算）→ 正常发布，你的 13.7.8 一定装得上
- **高于 `13.0`**（例如 14.0）→ **构建失败、不发布**，日志写明"这个包要求至少 macOS X，上游的 Electron 已不再支持 macOS 13"

这样你不会下到一个自己机器装不上的包。哪天上游抬高了 Electron 要求，你会收到失败邮件，日志里能看到要求的具体版本。换到 macOS 14+ 的机器后，只需改 workflow 里的 `DSH_MAX_MIN_SYSTEM`。

## 安装

```sh
# 1. 挂载 DMG，把 DeepSeek Harness.app 拖进 /Applications
# 2. 清除下载隔离标记，否则 Gatekeeper 会拦住首次启动
xattr -dr com.apple.quarantine "/Applications/DeepSeek Harness.app"
```

包里的 app id 是 `com.deepseek.harness`（官方发行版是 `com.deepseek.dsh`），两者可以并存，但会共用 `~/.dsh` 下的数据，不要同时跑。

## 已知边界

- **只构建上游最新一版**：上游连发多个版本时，中间的版本不会自动补。需要时手动 dispatch 填 `release_tag`。
- **未公证**：首次启动必然被 Gatekeeper 拦一次，属预期；公开分发需要 Apple 开发者证书。
- **Computer use 不可用**：这类构建不打包 Computer Use helper，且该功能要求 macOS 14+。
- **无自动更新**：unsigned 构建省略了更新源配置，新版本只能重新下载安装。

## 许可

上游为 MIT 许可，本仓库派生自 [FateLightX/deepseek-harness-macos-intel](https://github.com/FateLightX/deepseek-harness-macos-intel) 的构建思路。本仓库不提供任何官方支持。
