# Windows 11 Startup App Cleanup Guide

> A practical bilingual guide for deciding which Windows 11 startup apps to keep, disable, or investigate.
>
> Windows 11 开机自启动清理指南：帮助你判断哪些启动项应该保留，哪些可以关闭，哪些需要先确认用途。

## Why This Guide Exists

Many Windows PCs gradually collect startup apps: chat tools, launchers, updaters, cloud sync clients, hardware utilities, browser helpers, and vendor software. Some are useful. Many are not.

The goal is not to disable everything. The goal is to keep only the apps that provide real value immediately after boot.

很多 Windows 电脑用久之后，都会堆积一堆开机自启项：聊天软件、游戏平台、更新器、同步盘、硬件工具、浏览器后台服务、厂商软件等。

这个指南的目标不是“全部关掉”，而是只保留真正需要在开机后立刻运行的程序。

## Quick Rule

Before disabling a startup app, ask:

1. Is it security-related?
2. Is it required for hardware features such as touchpad gestures, keyboard hotkeys, battery protection, fingerprint login, audio control, or Bluetooth?
3. Do I use it within the first minute after every boot?
4. Would disabling it break a basic workflow instead of merely requiring one manual click?
5. Does it create value, or is it mostly showing notifications, updates, ads, or reminders?

If the answer to the first four questions is "no", the app is usually safe to disable from startup.

关闭一个启动项前，先问自己：

1. 它是不是安全防护相关？
2. 它是不是硬件功能需要的组件，比如触控板手势、键盘热键、电池保护、指纹、声卡控制或蓝牙？
3. 我是不是每次开机后一两分钟内几乎都会用它？
4. 关掉它是否会影响基本功能，而不只是需要我手动点开？
5. 它到底是在提供价值，还是只是在弹通知、提醒更新、推广服务？

如果前四个问题的答案都是“否”，它通常不需要开机自启。

## Where To Find Startup Apps

### Method 1: Task Manager

1. Right-click the taskbar.
2. Open **Task Manager**.
3. Go to **Startup apps**.
4. Sort by **Startup impact**.
5. Review high-impact apps first.

### Method 2: Settings

1. Open **Start**.
2. Go to **Settings**.
3. Open **Apps**.
4. Open **Startup**.
5. Turn off apps that do not need to launch automatically.

### Method 3: Search

Press the Windows key and search for:

```text
Startup apps
```

### Method 4: Startup Folders

If an app still launches after being disabled, check these folders:

```text
shell:startup
shell:common startup
```

Press `Win + R`, paste one command, and press Enter.

## Usually Keep

These are often worth keeping enabled:

- Windows Security or antivirus tools
- Input method tools, especially if you use Chinese/Japanese/Korean input
- Touchpad, keyboard hotkey, fingerprint, Bluetooth, and audio control utilities
- Laptop vendor utilities that manage battery protection, drivers, function keys, or device integration
- VPN, proxy, or sync tools that you genuinely need immediately after boot

通常建议保留：

- Windows 安全中心或杀毒软件
- 输入法相关组件，尤其是中文输入法
- 触控板、键盘热键、指纹、蓝牙、声卡控制工具
- 笔记本厂商工具，例如电池保护、驱动管理、快捷键、多屏协同等功能
- 你开机后马上需要的 VPN、代理或同步工具

## Usually Disable

These usually do not need to start with Windows:

- Microsoft Teams, if you do not need it immediately
- Skype
- Phone Link, if you do not connect your phone to the PC
- Xbox-related front-end apps, if you do not use the Xbox ecosystem
- Microsoft 365, Office Hub, Copilot entry apps, or similar launchers
- Game launchers such as Steam, Epic Games, Battle.net, WeGame
- Meeting tools that you do not use right after boot
- Music, video, download, or media apps
- Generic updaters, assistants, launchers, and helper apps
- AI clients that can simply be opened manually
- Cloud drives you do not depend on for active sync

通常可以关闭：

- Microsoft Teams，如果你不是开机马上开会
- Skype
- Phone Link，如果你不用电脑连接手机
- Xbox 相关前台应用，如果你不用 Xbox 生态
- Microsoft 365、Office Hub、Copilot 入口类应用
- Steam、Epic Games、Battle.net、WeGame 等游戏平台
- 不需要开机立刻使用的会议软件
- 音乐、视频、下载、媒体类软件
- 各种 Updater、Assistant、Hub、Launcher
- 可以手动打开的 AI 客户端
- 你不依赖实时同步的网盘

## Special Case: Microsoft Edge Background Startup

Microsoft Edge can keep background processes alive even when the browser is closed.

To disable this:

1. Open Microsoft Edge.
2. Go to **Settings**.
3. Open **System and performance**.
4. Turn off **Startup boost**.
5. Turn off **Continue running background extensions and apps when Microsoft Edge is closed**.

Edge 即使关闭窗口，也可能保留后台进程。

关闭方法：

1. 打开 Microsoft Edge。
2. 进入 **Settings / 设置**。
3. 打开 **System and performance / 系统和性能**。
4. 关闭 **Startup boost / 启动增强**。
5. 关闭 **Continue running background extensions and apps when Microsoft Edge is closed / 关闭 Microsoft Edge 后继续运行后台扩展和应用**。

## Recommended Cleanup Process

Do this in small batches:

1. Open **Task Manager > Startup apps**.
2. Sort by **Startup impact**.
3. Disable 5 to 8 obvious non-essential apps.
4. Restart the PC.
5. Check whether boot time improves.
6. Check whether any feature breaks.
7. Repeat only after confirming everything still works.

不要一次关掉 20 个启动项。更稳的做法是：

1. 打开 **任务管理器 > 启动应用**。
2. 按 **启动影响** 排序。
3. 先关闭 5 到 8 个明显不必要的软件。
4. 重启电脑。
5. 观察开机速度是否改善。
6. 检查是否有功能异常。
7. 确认正常后再做下一轮。

## Be Careful With Unknown Items

If an app name is unclear:

1. Right-click it.
2. Open file location.
3. Check the publisher and folder path.
4. Search the name online if necessary.
5. Do not disable drivers, input methods, hardware utilities, or security tools blindly.

如果启动项名字看不懂：

1. 右键查看文件位置。
2. 看发布者和所在目录。
3. 必要时搜索名称。
4. 不要盲目关闭驱动、输入法、硬件工具或安全组件。

## Summary

Keep startup apps that protect the system, enable hardware features, or support workflows you need immediately.

Disable startup apps that mainly exist to preload, advertise, update, notify, or save you a single manual click.

保留真正保护系统、支撑硬件功能、或开机后马上需要的工具。

关闭那些主要用于预加载、推广、更新、弹通知，或者只是为了少点一次鼠标的软件。

## License

This guide is shared under the MIT License.
