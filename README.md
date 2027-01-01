<div align="center">

<img src="logo.png" width="112" alt="Veber Launcher logo">

# Veber Launcher

**Apps by Veber Studio, installed with one click.**

[![Windows](https://img.shields.io/badge/Download-Windows-A7FF35?style=for-the-badge&labelColor=0B0D0A)](https://github.com/n1kyo-dev/veber-store-releases/releases/latest/download/VeberStoreSetup.exe)
&nbsp;
[![Linux](https://img.shields.io/badge/Download-Linux-A7FF35?style=for-the-badge&labelColor=0B0D0A)](https://github.com/n1kyo-dev/veber-store-releases/releases/latest/download/VeberStore-linux-x64.tar.gz)

[veberdesign.pl](https://veberdesign.pl/)

<br>

<img src="screenshot.png" width="860" alt="Veber Launcher on Windows">

</div>

## Features

- **One click** to install, open and uninstall apps
- **Checked downloads:** files are verified with SHA-256 before they run
- **Built-in updates:** the launcher tells you when a new version is out
- **App pages** with screenshots, version and changelog
- **My programs:** add your own games and programs, start them from the launcher or from a desktop shortcut and see the time played (the list stays on your computer)
- **Search**, an Installed tab, and animations you can turn off

## Apps

| App | Windows | Linux |
| --- | :---: | :---: |
| [Multi Roblox](https://github.com/n1kyo-dev/multi-roblox): several Roblox accounts at the same time | Yes | No |

More apps are coming with new versions of the launcher.

## Install

### Windows 10 / 11

1. Download `VeberStoreSetup.exe` and run it.
2. Click **Install**.

The installer is not digitally signed, so Windows may say *"Windows protected your PC"*. Click **More info**, then **Run anyway**.

No administrator rights are needed. To remove the launcher, use **Settings → Apps → Installed apps** in Windows.

### Linux (x86_64)

```sh
tar -xzf VeberStore-linux-x64.tar.gz
cd VeberStore-linux-x64
./install.sh
```

To remove it, run `~/.local/share/veber-store-app/uninstall.sh`.

## Updates

The launcher checks for a new version when it starts and then every hour. When there is one, click **Update now**.

## About

Veber Launcher is made by [Veber Studio](https://veberdesign.pl/). It is not open source: this repository holds the downloads only. All rights reserved.

The interface uses the [Syne](https://gitlab.com/bonjour-monde/fonderie/syne-typeface) font (SIL Open Font License). Multi Roblox is an independent project, not affiliated with Roblox Corporation.
