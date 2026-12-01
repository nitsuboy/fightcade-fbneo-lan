# FBNeo LAN Launcher

[English](README.md) | **简体中文**

> **在局域网里和朋友畅玩 FBNeo —— 无需服务器，无需输入命令，选好 ROM 就能开打。**

[![Build](https://github.com/nitsuboy/fightcade-fbneo-lan/actions/workflows/c-cpp.yml/badge.svg)](https://github.com/nitsuboy/fightcade-fbneo-lan/actions/workflows/c-cpp.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Language: C99](https://img.shields.io/badge/language-C99-00599C.svg)](#编译)
[![Made with raylib](https://img.shields.io/badge/made%20with-raylib-black.svg)](https://www.raylib.com/)
[![Platform: Windows | Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey.svg)](#环境要求)

这是一个小巧的桌面启动器，用于 **Fightcade 的 FBNeo**（`fcadefbneo.exe`），可以在**局域网内**发起一局**直连（direct connect）对战**。选择 ROM、自动找到局域网中的对手、选择 P1 或 P2，然后点击 **LAUNCH GAME** 即可。

## 为什么需要它

FBNeo 的直连对战功能很强大，但缺少好用的图形界面：每次都要用一长串命令行启动模拟器：

```text
fcadefbneo.exe quark:direct,<rom>,<port>,<peer-ip>,<peer-port>,<side>,0 -w
```

而且每次都要手动填对 IP、端口和 P1/P2。这个启动器帮你把这些全部搞定：

- 扫描 Fightcade 的 ROM 目录，用下拉框选择
- 自动发现同一网络中的其他玩家
- 自动填好端口和 `quark:direct,...` 参数
- 记住你的设置
- 显示启动命令、进程 ID 和退出码

## 功能

- **自动局域网发现** —— 通过 UDP `7500` 广播，按主机名 + IP 列出对手，无需手动找地址
- **ROM 选择器** —— 自动扫描 Fightcade FBNeo ROM 目录中的 `*.zip` 文件
- **P1 / P2 切换** —— 端口配对（7000/7001）自动处理
- **配置持久化** —— 保存在可执行文件旁边的 `fclauncher.ini`
- **实时输出面板** —— 显示启动命令、进程 ID、退出码/信号，支持鼠标滚轮滚动
- **可调整大小、支持键盘操作的界面** —— 用 Tab/↓/↑ 切换输入框，按 Enter 启动
- **跨平台** —— Windows 原生运行；Linux 上通过 **Wine** 运行 Windows 模拟器

## 截图

![FBNeo LAN Launcher](image.png)

## 工作原理

1. 启动后，程序每 2 秒向本网络的广播地址的 **7500** 端口发送一个包含主机名的 UDP 信标。
2. 其他启动器收到后回复，每个实例据此建立对手列表。
3. 启动游戏时，程序用包含 **7000** 和 **7001** 端口的直连参数字符串运行 FBNeo 模拟器（P1 与 P2 会互换端口）。`-w` 参数让游戏以窗口模式运行。
4. 程序会跟踪子进程，并在结束时打印退出状态。

无需中央服务器、无需端口转发、无需账号 —— 一切都在你的局域网内完成。

## 环境要求

- 已安装 **Fightcade**，并带有其 **FBNeo** 模拟器（`fcadefbneo.exe`）。
- 两台电脑都安装了**相同的 ROM**，且模拟器版本兼容。
- 两位玩家处于**同一局域网** —— 广播必须可用（部分 Wi-Fi 热点、访客网络、VLAN 和 VPN 会屏蔽广播）。
- **Windows**：C99 编译器 + make（w64devkit）以及 raylib。
- **Linux**：`wine`、raylib、C 编译器、make，以及用于选择目录的 `zenity` 或 `kdialog`。模拟器仍然是 Windows 的 `fcadefbneo.exe`，通过 Wine 运行。

## 编译

### Windows（w64devkit）

```sh
make
```

编译器必须能找到 raylib（部分 w64devkit 环境已自带）。如果找不到，请把 `RAYLIB_DIR` 指向你的 raylib 目录，并像 CI 那样传入对应的 `LDFLAGS`：

```bat
set "RAYLIB_DIR=%USERPROFILE%\raylib\raylib-6.0_win64_mingw-w64"
make CFLAGS="-Iinclude -I%RAYLIB_DIR%\include -O2 -Wall -Wextra -std=c99" LDFLAGS="-L%RAYLIB_DIR%\lib -lraylib -lopengl32 -lgdi32 -lwinmm -lshell32 -lole32 -lws2_32 -liphlpapi -mwindows"
```

### Linux

安装 raylib 和图形/开发头文件，然后编译：

```sh
# Debian/Ubuntu 示例（raylib 可来自 https://github.com/raysan5/raylib 或 texus PPA）
sudo apt install build-essential libraylib-dev libgl-dev libx11-dev
make
```

输出文件：Windows 为 `bin/fclauncher.exe`，Linux 为 `bin/fclauncher`。

GitHub Actions 工作流会编译两个平台，并把产物上传为 artifacts。

## 使用方法

1. 点击 **Browse**，选择你的 **Fightcade 目录**（即包含 `emulator/fbneo` 的那个目录）。
2. 在下拉框中选择一个 **ROM**（会自动扫描 `.zip` 文件）。
3. 手动填写 **Peer IP**，或点击 **Scan** 从 *Peers on LAN* 列表中选择对手。
4. 选择 **P1** 或 **P2** —— 另一位玩家必须选择相反的一方。
5. 点击 **LAUNCH GAME**。

底部面板会显示启动命令、游戏进程 ID，以及结束时的退出码。可用鼠标滚轮滚动。按 `Esc` 关闭对手列表。

## 配置文件

设置会在修改后约一秒自动保存到可执行文件旁边的 `fclauncher.ini`：

```ini
# FBNeo LAN Launcher config

fightcade_dir = C:\Fightcade
rom = kof98
peer_ip = 192.168.0.42
player = 0
```

如果还没有保存过目录，程序会回退使用 `FIGHTCADE_DIR` 环境变量。

## 常见问题

**“No peers found”（找不到对手）**
- 在两台电脑的防火墙中允许入站 **UDP 7500**。
- 确认两台机器在同一子网，并且网络允许广播。
- 扫描时保持两个启动器都处于打开状态 —— 发现信标会持续发送。

**能看到对手，但游戏连不上**
- 在两台机器之间放行 **7000** 和 **7001**（UDP/TCP）。
- 确认一方是 **P1**，另一方是 **P2**。
- 确认双方使用完全相同的 ROM 和兼容的 FBNeo 版本。

**Linux 相关**
- 选择目录需要 `zenity` 或 `kdialog`。
- Linux 下从 `<fightcade_dir>/ROMs/FBNeo ROMs/` 读取 ROM，而 Windows 下路径为 `<fightcade_dir>\emulator\fbneo\ROMs\`。
- 如果 `wine` 不在 `PATH` 中，启动器无法启动模拟器。

## 相关项目

- **[FBNeo LAN Launcher for macOS](https://github.com/rupertkock/fbneo-lan-launcher-macos)**（作者 [@rupertkock](https://github.com/rupertkock)）—— 一个独立的 macOS 启动器，使用相同的 FBNeo 直连参数格式。如果你在 Mac 上游戏，请使用它。

## 免责声明

本项目与 Fightcade 或 FBNeo 无关联，也未获得其认可。它只是一个启动你已安装软件的图形前端。请仅使用你有合法权限使用的 ROM。

## 许可证

[MIT](LICENSE) © nitsuboy
