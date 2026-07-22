# VoxCoder

> Use your phone as a wireless remote control and microphone for efficient coding through voice and shortcut buttons.
>
> 用手机作为无线遥控器和麦克风，通过语音和快捷按钮在电脑上高效编程。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Android-blue)](https://github.com/yourname/voxcoder)
[![Language](https://img.shields.io/badge/Language-Python%20%7C%20Kotlin-orange)](https://github.com/yourname/voxcoder)
[![i18n](https://img.shields.io/badge/i18n-中文%20%7C%20English-green)](https://github.com/yourname/voxcoder)

## Introduction / 简介

**VoxCoder** is a cross-platform productivity tool that turns your Android phone into a wireless remote control and microphone for your computer. It supports **Wi-Fi** or **Bluetooth BLE** connections, enabling voice input, shortcut keys, and code template syncing to make coding more efficient.

VoxCoder 是一款跨平台开发效率工具，将 Android 手机变为电脑的无线遥控器和麦克风。支持通过 **Wi-Fi** 或 **蓝牙 BLE** 连接，实现语音输入、快捷按键、代码模板同步等功能，让编程更高效。

### Features / 核心功能

- 🎤 **Voice Input / 语音输入** — Phone recording with OPUS encoding, forwarded to speech recognition software via virtual audio device
- ⌨️ **Shortcut Keys / 快捷按键** — 18 common programming keys (Enter/Tab/Backspace/Arrows/Undo/Save/Copy/Cut/Paste, etc.)
- 📋 **Code Templates / 代码模板** — 39 code snippets in Python/JavaScript/Java, one-tap insert
- 🔗 **Dual-Channel / 双通道连接** — Wi-Fi (low latency) and Bluetooth BLE (wireless) with manual switching
- 🔐 **PIN Pairing / PIN 配对** — 6-digit PIN authentication with device fingerprint trust mechanism
- 🌓 **Day/Night Theme / 日夜主题** — Both PC and Android support day/night themes
- 🌐 **Bilingual / 中英双语** — Auto-detect system language, manual switch between Chinese and English
- 🔄 **Auto Reconnect / 自动重连** — Auto-recovery on network fluctuation, Wi-Fi switch, or sleep wake-up
- 📡 **mDNS Discovery / mDNS 发现** — Auto-scan for VoxCoder services on LAN, no manual IP entry needed

## 截图

<!-- TODO: 添加截图 -->
| PC 端 | Android 端 |
|:---:|:---:|
| PC GUI | Android App |

## 快速开始

### 环境要求

**PC 端（Windows）**
- Windows 10/11（64 位）
- Python 3.10+（开发运行）或直接使用打包好的 exe（免安装）
- VB-Audio Virtual Cable（虚拟音频设备，语音输入必需）

**Android 端**
- Android 8.0 (API 26) 及以上
- 支持 BLE 的设备（使用蓝牙连接时）

### 方式一：使用打包好的程序（推荐普通用户）

1. 从 [Releases](../../releases) 下载最新版本
   - `VoxCoder.exe` — PC 端程序（免安装）
   - `VoxCoder.apk` — Android 安装包
2. 安装 [VB-Audio Virtual Cable](https://vb-audio.com/Cable/)（语音输入需要）
3. 运行 `VoxCoder.exe`，记录显示的 PIN 码
4. 手机安装 `VoxCoder.apk`，扫描或输入 IP 连接，输入 PIN 配对

### 方式二：从源码构建

#### PC 端

```bash
cd server
pip install -r requirements.txt

# 运行
python main.py

# 打包为 exe（需要 PyInstaller）
pyinstaller voxcoder.spec --noconfirm --clean
# 产物在 dist/VoxCoder.exe
```

#### Android 端

```bash
cd android
# 使用 Android Studio 打开 android/ 目录构建
# 或命令行构建：
./gradlew assembleDebug
# 产物在 app/build/outputs/apk/debug/app-debug.apk
```

## 架构

```
┌─────────────┐         Wi-Fi / BLE          ┌─────────────┐
│  Android App │ ◄──────────────────────────► │   PC Server  │
│  (Kotlin)    │    二进制帧协议 + OPUS 音频    │  (Python)    │
└─────────────┘                              └─────────────┘
      │                                            │
      ├─ DiscoverActivity (mDNS 扫描)              ├─ TCP Server (asyncio)
      ├─ AuthActivity (PIN 认证)                   ├─ BLE Client (bleak Central)
      ├─ MainActivity (按键/语音)                  ├─ Key Engine (pynput)
      ├─ TemplateActivity (代码模板)               ├─ Audio Engine (OPUS/PCM)
      └─ SettingsActivity (配置)                   ├─ Template Manager
                                                   ├─ mDNS Broadcaster
                                                   └─ tkinter GUI
```

### 通信协议

自定义二进制帧协议，帧格式：`[魔数 2B][类型 1B][载荷长度 4B][载荷 NB]`

支持 15 种消息类型：按键、文本、音频（OPUS/PCM）、心跳、认证、模板同步、设备管理等。

详细设计见 [promote.md](promote.md)。

## 项目结构

```
voxcoder/
├── server/                  # PC 端（Python）
│   ├── main.py              # 入口
│   ├── gui.py               # tkinter GUI（双语 + 日夜主题）
│   ├── i18n.py              # 国际化模块（中英文翻译）
│   ├── config.json          # 配置（含 language 设置）
│   ├── core/                # 核心模块
│   │   ├── protocol.py      # 二进制帧协议
│   │   ├── server.py        # TCP 服务器
│   │   ├── ble_client.py    # BLE Central 客户端
│   │   ├── auth.py          # PIN 认证
│   │   ├── key_engine.py    # 按键模拟
│   │   ├── audio_engine.py  # 音频转发
│   │   └── template_manager.py
│   ├── discovery/           # mDNS 发现
│   ├── utils/               # 工具模块
│   ├── templates/           # 代码模板
│   └── voxcoder.spec        # PyInstaller 配置（console=False 无黑窗口）
├── android/                 # Android 端（Kotlin）
│   └── app/src/main/
│       ├── java/com/voxcoder/app/
│       │   ├── protocol/    # 协议层
│       │   ├── network/     # 网络层（TCP + BLE）
│       │   ├── audio/       # 音频采集与编码
│       │   └── ui/          # 界面
│       └── res/             # 资源文件
│           ├── values/          # 中文 strings.xml（默认）
│           ├── values-en/       # 英文 strings.xml
│           ├── values-night/    # 夜间配色
│           └── drawable/        # 图形资源
├── promote.md               # 技术方案文档
├── 进展.md                   # 项目进展记录
├── LICENSE                  # MIT 许可证
└── .gitignore
```

## 配置说明

### PC 端配置（`server/config.json`）

```json
{
    "language": "auto",
    "server": {
        "host": "0.0.0.0",
        "port": 8765
    }
}
```

**语言设置 / Language Setting**:
- `"auto"` — 自动检测系统语言 / Auto-detect system language（默认）
- `"zh"` — 强制中文 / Force Chinese
- `"en"` — 强制英文 / Force English
- 也可在 GUI 界面点击"EN"/"中"按钮手动切换 / Or click "EN"/"中" button in GUI to switch manually

### 语音输入配置

1. 安装 [VB-Audio Virtual Cable](https://vb-audio.com/Cable/)
2. 将系统默认输入设备设为 "CABLE Output"
3. VoxCoder 会自动检测虚拟音频设备并转发音频
4. 手机录音 → OPUS 编码 → 传输 → PC 解码 → 虚拟音频设备 → 语音识别软件

## 开发

### 技术栈

| 端 | 语言 | 框架/库 |
|:---|:---|:---|
| PC | Python 3.10+ | asyncio, tkinter, bleak, pynput, opuslib, zeroconf, pystray, Pillow |
| Android | Kotlin | AndroidX, AppCompat, Gson, MediaCodec, BluetoothGattServer |

### 构建

- PC exe：`pyinstaller voxcoder.spec --noconfirm --clean`
- Android APK：`./gradlew assembleDebug`（需 Android Studio + JDK 17）

详见 [进展.md](进展.md)。

## 开源协议

[MIT License](LICENSE)

## 致谢

- [bleak](https://github.com/hbldh/bleak) — 跨平台 BLE 客户端
- [pynput](https://github.com/moses-palmer/pynput) — 键盘鼠标控制
- [opuslib](https://github.com/他都听不见/opuslib) — OPUS 编解码
- [zeroconf](https://github.com/jstasiak/python-zeroconf) — mDNS 服务发现
- [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) — 虚拟音频设备
