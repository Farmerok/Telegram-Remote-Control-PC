<div align="center">

# 🛡️ PCGuardControl

**Remote control of a Windows computer via Telegram**

![Windows](https://img.shields.io/badge/Windows-7%20%7C%208%20%7C%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)

[Introduction](#-introduction) •
[Features](#-key-features) •
[Systems](#️-supported-systems) •
[Setup](#️-script-setup) •
[Proxy](#-proxy-setup) •
[Launch](#-how-to-get-launch-data)

</div>

---

## 📝 Introduction

Welcome to **PCGuardControl** — a tool for remotely controlling your own Windows computer via Telegram.

The bot lets you perform everyday PC actions right from a chat: manage power and sound, work with files and applications, get screenshots, control processes, use a remote mouse and keyboard, start screen and camera streaming, and much more.

**One or several administrators** are supported. For example, you can give access to several trusted users on the same computer.

The project receives updates with fixes, improvements and new features.

---

## 🌟 Key Features

🔧 **Convenient navigation** — the main functions are organized into clear sections: system, streaming, processes, multimedia, applications, plugins and other tools.

> 👇 Click a section to expand a mini gallery and description.

<details open>
<summary><b>📡 Live streaming</b></summary>

<br>

<p align="center">
  <img src="resource/image/primarymenuserver.png" width="275" align="top" alt="Streaming mode selection">
  <img src="resource/image/livecamera.png" width="275" align="top" alt="Camera">
  <img src="resource/image/livedesktop.png" width="275" align="top" alt="Desktop">
  <img src="resource/image/desktop-func.png" width="275" align="top" alt="Functions">
  <img src="resource/image/liveFileManager.png" width="275" align="top" alt="File manager">
</p>

- **🖥️ Live streaming** — watch the desktop in real time, choose the monitor, FPS, quality and scale. Separate audio streaming is supported: you can listen to the microphone and system sound.
  - **📁 File manager** — the stream includes a full file manager: browse files, use preview, download and delete them.
- **📸 Camera** — get images from connected cameras and use video surveillance via Telegram. Audio streaming is available: you can listen to the microphone and system sound.

</details>

<details>
<summary><b>🤖 Bot and settings</b></summary>

<br>

<p align="center">
  <img src="resource/image/language.png" width="275" align="top" alt="Interface language">
  <img src="resource/image/botconfig.png" width="275" align="top" alt="Bot configuration">
  <img src="resource/image/panelbot.png" width="275" align="top" alt="Bot panel">
  <img src="resource/image/preferences.png" width="275" align="top" alt="Bot preferences">
</p>

- **🌍 8 interface languages** — English, Ukrainian, Russian, Spanish, Italian, French, German and Arabic.
- **🤖 Bot configuration** — manage administrators, token, proxy, users and configuration location. Access to the bot's functions and sections can be configured separately for each administrator.
- **⚙️ Bot panel** — the bot panel provides:
  - bot restart;
  - restart with administrator rights;
  - bot shutdown;
  - enabling/disabling notifications;
  - language change;
  - update center;
  - autostart management;
  - settings;
  - configuration reset;
  - bot configuration;
  - bot performance profile selection.

</details>

<details>
<summary><b>🧰 System and power</b></summary>

<br>

<p align="center">
  <img src="resource/image/panelsystem.png" width="275" align="top" alt="System panel">
  <img src="resource/image/systemSection.png" width="275" align="top" alt="Windows management">
  <img src="resource/image/PowerPC.png" width="275" align="top" alt="Power management">
</p>

- **🧰 System panel** — quick access to the system, dangerous functions, cleanup, program installer, applications, live streaming, processes, media, modules and plugins.
- **🖥️ Windows management** — power, screen lock, logout, network, Wi‑Fi, Explorer restart, brightness, battery, anti-theft and motion sensor.
- **🔋 Power management** — shut down, restart or hibernate the PC immediately or on a timer. Manual time entry and cancellation of a scheduled action are available.

</details>

<details>
<summary><b>🎵 Multimedia, mouse and keyboard</b></summary>

<br>

<p align="center">
  <img src="resource/image/playersettings.png" width="400" align="top" alt="Multimedia control">
  <img src="resource/image/devicecontrol.png" width="359" align="top" alt="Keyboard, mouse and clipboard">
</p>

- **🎵 Multimedia control** — control playback and volume: pause/resume, previous/next track, mute and volume level adjustment.
- **🖱️ Keyboard, mouse and clipboard** — control the mouse and keyboard, type text, send key combinations and work with the clipboard.

</details>

<details>
<summary><b>🖼️ Screenshots and recording</b></summary>

<br>

<p align="center">
  <img src="resource/image/takescreenshot.png" width="480" align="top" alt="Screenshots">
  <img src="resource/image/recording.png" width="340" align="top" alt="Recording">
  <img src="resource/image/recordingexample.png" width="340" align="top" alt="Screen recording example">
</p>

- **🖼️ Screenshots** — capture one or all monitors, enable cursor display, choose the image format, size and default monitor.
- **🎬 Recording** — take screenshots and camera photos, record webcam video, the screen of one or all monitors, and audio from a selected microphone. For recording you can choose the device, monitor and duration.

</details>

<details>
<summary><b>📊 Processes</b></summary>

<br>

<p align="center">
  <img src="resource/image/processmonitoring.png" width="400" align="top" alt="Process monitoring">
  <img src="resource/image/checkprocess.png" width="400" align="top" alt="Process manager">
</p>

- **📊 Process monitoring** — track application launches, use a blacklist and receive notifications about detected or unknown processes.
- **🗂️ Process manager** — view running processes, PIDs, load, parent/child relationships, use search and terminate the selected process.

</details>

<details>
<summary><b>🌐 Browser and applications</b></summary>

<br>

<p align="center">
  <img src="resource/image/browsercontrol.png" width="275" align="top" alt="Browser control">
  <img src="resource/image/installerapp.png" width="275" align="top" alt="Program installation">
  <img src="resource/image/myaplication.png" width="275" align="top" alt="My applications">
</p>

- **🌐 Browser control** — switch pages, refresh a tab, search, open new tabs, scroll the page and close tabs or the browser.
- **🔧 Program installation** — install applications via Chocolatey: choose categories, use search, multi-install, update outdated packages or enter a program name manually.
- **🈸 My applications** — add your own programs with a name and file path, then launch, edit or remove them from the list.

</details>

<details>
<summary><b>📂 File manager</b></summary>

<br>

<p align="center">
  <img src="resource/image/filemanager.png" width="350" align="top" alt="File manager">
  <img src="resource/image/Examplefilemanager.png" width="350" align="top" alt="File viewing example">
</p>

- **📂 File manager** — view the current directory and the number of folders and files, move between drives and directories, go back and manage files right from Telegram.

</details>

<details>
<summary><b>🔘 Auto-clicker, pranks and dangerous functions</b></summary>

<br>

<p align="center">
  <img src="resource/image/clicker.png" width="275" align="top" alt="Auto-clicker">
  <img src="resource/image/jokemenu.png" width="275" align="top" alt="Prank menu">
  <img src="resource/image/scaryfunc.png" width="275" align="top" alt="Dangerous functions">
</p>

- **🔘 Auto-clicker** — start automatic mouse or keyboard presses and pause them right from Telegram.
- **🤡 Prank menu** — beep, system warnings, chaotic mouse movement, screen freeze, audio playback, text-to-speech and active window shaking.
- **⚠️ Dangerous functions** — a separate section for high-risk actions, including triggering a BSOD and force-terminating a process.

</details>

---

## 📂 File and folder management

PCGuardControl lets you work with the computer's file system without direct access to the desktop.

| | Feature | Description |
|:-:|:--|:--|
| 📁 | **Folder navigation** | Move between directories and view their contents. |
| 📂 | **Creating folders** | Create new directories in the chosen location. |
| ✏️ | **Renaming** | Change the names of files and folders. |
| 🔍 | **Viewing contents** | Get a list of files and folders in the current directory. |
| 📥 | **Upload to PC** | Send files from Telegram to the computer. |
| 📤 | **Download from PC** | Receive the files you need from the computer in Telegram. |
| 🚀 | **Launching files** | Open files and programs from the chosen directory. |
| 🗑️ | **Deletion** | Delete selected files and folders. |
| 🔗 | **Download by link** | Download files to the PC by a direct link. |

---

## 🛠️ Additional features

| | Feature | Description |
|:-:|:--|:--|
| 💻 | **Console** | Run Windows commands remotely. |
| ✍️ | **Text input** | Type text on the computer via Telegram. |
| ⌨️ | **Key combinations** | Send custom keyboard shortcuts. |
| 📦 | **Clipboard** | View and change the clipboard contents. |
| 👀 | **Clipboard monitoring** | Get notifications when it changes. |
| 🗣️ | **Voice messages** | Send audio to be played on the computer. |
| 🛡️ | **Firewall** | Manage the Windows Firewall state from the bot. |
| 🖥️ | **Monitor control** | Turn the monitor on or off. |
| ⌨️ | **Input lock** | Restrict the use of the mouse and keyboard. |
| 🪫 | **Battery control** | Track the laptop's charge and receive notifications. |
| 🗂️ | **Explorer restart** | Restart Windows Explorer without rebooting the PC. |
| 🌐 | **Network and Wi‑Fi** | Manage network functions and Wi‑Fi settings. |
| 👮 | **Anti-theft** | Enable a protection mode that can lock the screen when activity is detected. |
| 🎥 | **Motion sensor** | Use the camera to detect motion. |
| 🧩 | **Modules and plugins** | Extend the bot's capabilities through separate modules and the plugin manager. |
| 🧹 | **Cleanup panel** | Quick access to cleanup functions. |
| 🗓️ | **Task scheduler** | Run tasks at a set time, daily or on a schedule. |
| 💾 | **Configuration backups** | Create a configuration backup and restore it. |
| 🗃️ | **Plugin import and backups** | Import plugins and create backups of them. |
| 🔌 | **USB notifications** | Get notifications when USB devices are connected and disconnected. |
| 🔒 | **USB drive blocking** | Block the use of USB drives and monitor it. |
| 📡 | **Background monitoring** | Monitor the network and USB activity in the background. |
| 🔁 | **Reboot to BIOS/UEFI** | Reboot the computer straight into BIOS/UEFI. |
| ⚡ | **Power plan** | Choose a Windows power plan. |
| ℹ️ | **Computer information** | View information about the computer. |
| 🪟 | **Window management** | Manage active windows. |
| 🚫 | **User blocking** | Block users and set individual messages for blocked ones. |
| 🎹 | **Keystroke recording** | Record keystrokes in addition to regular text input. |

---

## 🖼️ Wallpaper management

| | Feature | Description |
|:-:|:--|:--|
| 📥 | **Image upload** | Save the desired picture on the computer. |
| 🎨 | **Setting wallpaper** | Send an image via Telegram and set it as the desktop background. |

---

## 💬 Notifications

| | Feature | Description |
|:-:|:--|:--|
| 📝 | **System notifications** | Show messages on the computer. |
| 🔔 | **Bot notifications** | Enable or disable notifications via the panel. |
| 🚀 | **Startup notification** | Configure the bot startup notification: appearance, frequency, detail level and selectable fields. |
| 📢 | **Update notification** | The bot can report the release of a new version. |
| 💡 | **Hints** | If needed, you can enable hints for individual functions. |

---

## 🤖 Bot configuration

From Telegram you can open a separate configuration panel and manage:

- **administrators** — add and remove administrators, and separately configure each one's access to the needed bot functions and sections;
- the Telegram bot token;
- proxy;
- users;
- the configuration directory.

---

## 🖥️ Supported systems

| System | Support | Note |
|:--|:-:|:--|
| Linux | ❌ | Not supported |
| macOS | ❌ | Not supported |
| Windows 7 | ✔️ | Autostart may need to be enabled manually via `msconfig` |
| Windows 8 | ✔️ | Autostart can be checked via `Task Manager → Startup` |
| Windows 10 | ✔️ | Supported |
| Windows 11 | ✔️ | Supported |

---

## ⚠️ Important information

> - The project is **proprietary** and has no open source code.
> - Remote control, process, input, file and system functions may attract increased attention from antivirus software.
> - Download the program only from a source you trust.
> - Do not use the same Telegram token in several instances of the program at once.
> - Before using functions from the **Dangerous functions** section, carefully check the selected action.
> - Use the program only on your own computer or on devices you are permitted to control.

### What is `update.exe`?

`update.exe` is used to update PCGuardControl. It lets you download and install a new version without a full manual reinstall.

### About antivirus detections

Some antivirus programs may react to remote control software because of its functions for working with the system, processes, files, input and network.

If your antivirus shows a warning:

1. make sure the file was obtained from an official or trusted source;
2. check the file with the tools available to you;
3. add it to exclusions only if you are sure of the file's origin.

### 🚨 Disclaimer

> **The developers are not responsible for illegal or unauthorized use of the program.**
>
> Do not use PCGuardControl to access other people's devices without permission, interfere with other people's systems, or for actions that violate the law and the rights of others.

---

## ⚙️ Script setup

There are two ways to perform the initial setup.

### Option 1 — automatic

1. Run the program.
2. If `settings.ini` is missing, it will be created automatically.
3. Enter the Telegram bot token and the administrator ID.

### Option 2 — manual

Create a `settings.ini` file next to the program:

```ini
[BotConfig]
token = YOUR_BOT_TOKEN
admin_list = 123456789, 987654321

[Proxy]
use_proxy = False
proxy_type = http
proxy_url = ip:port
proxy_user =
proxy_pass =
```

> 💡 The `[Proxy]` section is optional. If you don't use a proxy, leave `use_proxy = False`. If necessary, the program can create missing parameters automatically.

---

## 🌐 Proxy setup

A proxy can be used if a direct connection to Telegram is unavailable or a different connection route is needed.

<table>
<tr>
<td valign="top" width="50%">

**With login and password**

```ini
[Proxy]
use_proxy = True
proxy_type = http
proxy_url = 45.67.89.10:3128
proxy_user = mylogin
proxy_pass = mypassword
```

</td>
<td valign="top" width="50%">

**Without authentication**

```ini
[Proxy]
use_proxy = True
proxy_type = http
proxy_url = 45.67.89.10:3128
proxy_user =
proxy_pass =
```

</td>
</tr>
</table>

Supported types: `http`, `https`, `socks5`.

> ⚠️ Free public proxies are often unstable and may stop working at any moment.

If the proxy is unavailable at startup, the bot makes up to **3 connection attempts**, then disables the proxy and starts with a direct connection. If the proxy stops working while the bot is running, it also switches to a direct connection and sends a notification to Telegram.

You can configure or change the proxy directly in the bot:

**Bot panel → Bot configuration → Proxy**

---

## 🔑 How to get launch data

### 1. Telegram bot token

1. Open [@BotFather](https://t.me/BotFather).
2. Send the `/newbot` command.
3. Follow Telegram's instructions.
4. Copy the received token into the `token` parameter of the `settings.ini` file.

Format example:

```text
123456789:ABCDefghIJKLMNOPQRSTUVWXYZ
```

> 🔐 **Never share your real bot token.** It can be used to gain control of your bot.

### 2. Administrator's Telegram ID

You can get your Telegram ID through special info bots, for example `@userinfobot`.

Add the ID to:

```ini
admin_list = 123456789
```

For several administrators, specify the IDs separated by commas:

```ini
admin_list = 123456789, 987654321
```

---

<div align="center">

⬆️ [Back to top](#️-pcguardcontrol)

</div>