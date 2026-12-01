# 用 Codex 操作手机

把手机用数据线接到自己的电脑，在 Codex 聊天框里说出要做的事。这个仓库有两个可单独安装的插件，共用本机的 Mobile Next。小米或 Redmi 用户选「小米手机操作助手」，Mac 上的 iPhone 用户选「iPhone 操作助手」。[Mobile Next 项目](https://github.com/mobile-next/mobile-mcp)

## 小米或 Redmi 快速开始

### 1. 准备电脑和手机

1. 在操作手机的电脑上安装支持 `codex plugin` 命令的 Codex CLI、Node.js 20 或更高版本、Android SDK Platform-Tools。把解压得到的 `platform-tools` 目录加到 PATH，重新打开终端，确认 `node --version`、`adb version` 和 `codex plugin --help` 都能运行。Windows 用原生 PowerShell 或命令提示符，并让 Codex 使用同一套 Windows 环境。[Codex CLI](https://developers.openai.com/codex/cli/) · [Node.js](https://nodejs.org/en/download) · [Android Platform-Tools 下载](https://developer.android.com/tools/releases/platform-tools)
2. 手机上进入「设置 → 关于手机／我的设备 → 详细信息与规格」，连续点击 OS 或 MIUI 版本直到提示已进入开发者模式。回到「更多设置 → 开发者选项」，开启「USB 调试」。菜单名称随机型、系统版本略有差异。[小米开发者选项](https://www.mi.com/global/support/faq/details/KA-168765/) · [小米 USB 调试说明](https://www.mi.com/global/support/article/KA-06515/)
3. 用支持数据传输的 USB 线连接，解锁手机。在电脑终端运行 `adb devices -l`，在手机上允许这台电脑调试，再运行一次。找到你的小米，状态列显示 `device` 就可以继续。`unauthorized` 表示手机尚待授权。列表为空时先检查线缆和 USB 接口，Windows 再检查对应机型的 OEM 驱动。[ADB 文档](https://developer.android.com/tools/adb) · [Windows USB 驱动](https://developer.android.com/studio/run/oem-usb)

### 2. 注册 Mobile Next

先运行 `codex mcp list`。如果已有可用的 `mobile-mcp`，直接进入下一步。首次配置时按电脑系统选一条命令，在终端运行。这里固定使用上游 1.0.18，首次启动需要联网获取软件包。

**macOS**

```sh
codex mcp add mobile-mcp -- npx -y "@mobilenext/mobile-mcp@1.0.18"
```

**Windows 原生终端**

```powershell
codex mcp add mobile-mcp -- cmd.exe /d /c npx -y "@mobilenext/mobile-mcp@1.0.18"
```

### 3. 安装小米插件

在能访问仓库的电脑上运行下面两行。通过 Git 仓库在线安装需要本机有 Git。

```sh
codex plugin marketplace add jumpchan773-eng/codex-phone-control --ref main
codex plugin add xiaomi-android-control@codex-phone-control
```

**通过 ZIP 安装**也可以。收到同事发来的仓库 ZIP 后，解压并保留整个目录，在包含本 README 的那一层打开终端，运行下面两行。这种方式无需 GitHub 账号。

```sh
codex plugin marketplace add .
codex plugin add xiaomi-android-control@codex-phone-control
```

### 4. 用系统设置做第一次验证

打开新的 Codex 对话，把下面两句话依次发到聊天框。

> $control-xiaomi 只检查我的小米手机是否在线。

> $control-xiaomi 打开我手机上的系统设置，进入「显示」或「显示与亮度」，读出标题后停下，保留现有设置。

第一句检查设备发现。第二句分别验证能否打开 App、读取页面和点击条目。上游支持通过 ADB 操作 Android 真机；这个适配尚未在收件人的具体小米机型上实测。MIUI／HyperOS 版本、应用的无障碍支持和系统权限都会影响结果。若能读取屏幕但点击报输入权限错误，可按机型核对「USB 调试（安全设置）」并由机主决定是否开启。Android 官方列举了 Redmi K40 等部分 Android 12 机型需开启该选项并重启的情形。[Android 真机说明](https://developer.android.com/studio/run/device) · [Mobile Next 安卓实机指南](https://github.com/mobile-next/mobile-mcp/wiki/Getting-Started-with-Android-Physical-Device)

## 在 Mac 上使用 iPhone

按上面的 macOS 命令配置 Mobile Next，按上游真机指南配置 Xcode、配对信任、开发者模式及 WebDriverAgent。完成插件市场注册后，在终端运行下面的安装命令，再在 Codex 聊天框输入 `$control-iphone 只检查我的 iPhone 是否在线。` [Mobile Next iPhone 实机指南](https://github.com/mobile-next/mobile-mcp/wiki/Getting-Started-with-iOS-Real-Device)

```sh
codex plugin add iphone-control@codex-phone-control
```
