# 用 Codex 操作手机

把手机接到电脑，在 Codex 里指定要用的 App、要做的事和停在哪里。两个插件都使用电脑上的 [Mobile Next](https://github.com/mobile-next/mobile-mcp)，可以单独安装。

| 手机 | 电脑 | 插件 | 聊天框入口 |
| --- | --- | --- | --- |
| 小米、Redmi | Windows 或 Mac | 小米手机操作助手 | `$control-xiaomi` |
| iPhone | Mac | iPhone 操作助手 | `$control-iphone` |

## 0.2.0 可以怎么用

- **只看演示**　`$control-iphone 我来操作。每次我说“记这一步”，只看当前页面。最后结合我的口述整理步骤。` 每个节点记录页面、动作和可见结果。中间没看到的操作会标明，录屏需另外提出。
- **限定操作范围**　`$control-xiaomi 打开设置，进入“显示与亮度”，读出页面标题就停下。` 如果目标是同名联系人或相似记录，助手会先核对列表里的识别信息。
- **只填草稿**　`$control-iphone 在当前已打开的对话框里填入“我两点到”，保留已有文字，停在发送前。` 助手会核对输入框和实际回显。中断后先检查哪些动作已经生效，避免重复填写或发送。

## 首次安装

### 1. 在电脑上准备 Mobile Next

安装支持 `codex plugin` 命令的 [Codex CLI](https://developers.openai.com/codex/cli/) 和 [Node.js 20 或更高版本](https://nodejs.org/en/download)。在终端运行 `codex mcp list`。如果已有可用的 `mobile-mcp`，进入下一步。首次配置按电脑系统选一条命令，首次启动需联网下载依赖。

**macOS**

```sh
codex mcp add mobile-mcp -- npx -y "@mobilenext/mobile-mcp@1.0.18"
```

**Windows 原生 PowerShell 或命令提示符**

```powershell
codex mcp add mobile-mcp -- cmd.exe /d /c npx -y "@mobilenext/mobile-mcp@1.0.18"
```

### 2. 连接自己的手机

**小米或 Redmi**

1. 下载 [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)，将解压得到的 `platform-tools` 目录加入 PATH。若已设置 `ANDROID_HOME`，检查它指向这个目录的上一级。重开终端，确认 `adb version` 可用。Windows 上让 Codex 和 ADB 在同一套原生系统环境运行。
2. 进入「设置 → 关于手机／我的设备 → 详细信息与规格」，连续点击 OS 或 MIUI 版本，直到开启开发者模式。在「更多设置 → 开发者选项」中打开 USB 调试。各机型菜单名称可能有差异。[小米开发者选项](https://www.mi.com/global/support/faq/details/KA-168765/) · [小米 USB 调试说明](https://www.mi.com/global/support/article/KA-06515/)
3. 用支持数据传输的 USB 线连接，解锁手机，运行 `adb devices -l`。在手机上允许这台电脑调试，再运行一次，确认目标手机状态为 `device`。[Mobile Next 安卓真机指南](https://github.com/mobile-next/mobile-mcp/wiki/Getting-Started-with-Android-Physical-Device)

**iPhone**

在 Mac 上配置 Xcode 与 WebDriverAgent。用数据线连接 iPhone，完成配对信任，开启开发者模式并按系统提示重启。[Mobile Next iPhone 真机指南](https://github.com/mobile-next/mobile-mcp/wiki/Getting-Started-with-iOS-Real-Device)

### 3. 注册插件市场并按机型安装

有 Git 时，在电脑终端运行下面的命令注册市场。

```sh
codex plugin marketplace add jumpchan773-eng/codex-phone-control --ref main
```

也可以免 GitHub 账号[下载 ZIP](https://github.com/jumpchan773-eng/codex-phone-control/archive/refs/heads/main.zip)。完整解压并保留目录，在包含本 README 的那一层运行 `codex plugin marketplace add .`。

注册后按机型选一条安装命令。

**小米或 Redmi**

```sh
codex plugin add xiaomi-android-control@codex-phone-control
```

**iPhone**

```sh
codex plugin add iphone-control@codex-phone-control
```

### 4. 分两步验证

新开 Codex 对话，先输入 `$control-xiaomi 只检查我的小米手机是否在线。` 或 `$control-iphone 只检查我的 iPhone 是否在线。` 这一步只检查设备发现。接着让助手打开系统设置，进入一个指定的子页面并读出标题，验证页面读取和点击。

若小米手机显示 `unauthorized`，解锁并确认授权。显示 `offline` 时重连。设备列表为空时检查线缆、接口和 [Windows OEM 驱动](https://developer.android.com/studio/run/oem-usb)。如果可以读屏但点击报权限错误，部分机型还需由机主核对「USB 调试（安全设置）」并按提示重启。实际输入、点击和页面读取取决于机型、系统版本与 App 的界面支持。[Android 真机说明](https://developer.android.com/studio/run/device)

## 已安装的用户如何更新

通过 Git 注册的用户先运行 `codex plugin marketplace upgrade codex-phone-control`。通过 ZIP 注册的用户把新版解压到原来的市场目录，确认其中包含隐藏目录 `.agents` 和各插件的 `.codex-plugin`。

重新运行上方对应机型的安装命令，随后用 `codex plugin list --marketplace codex-phone-control --json` 核对已安装版本，打开新对话使用。
