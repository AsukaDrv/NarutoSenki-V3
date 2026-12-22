# Naruto Senki V3

![logo](Doc/images/naruto-senki-v2.png)

[![Build Android APK](https://github.com/AsukaDrv/NarutoSenki-V3/actions/workflows/android.yml/badge.svg)](https://github.com/AsukaDrv/NarutoSenki-V3/actions/workflows/android.yml)

A 2D MOBA-style fan game built with cocos2d-x 2.2.6, C++ and Lua.

## Features

- Game modes: 1v1, 3v3, 4v4, Boss, Clone, Deathmatch, Random Deathmatch and Hardcore
- Local multiplayer on Android over Wi-Fi LAN, hotspot or Bluetooth, plus online play through a WebSocket relay
- Lua mod system for custom heroes and modes (`projects/NarutoSenki/mods`)
- Android 7.0+ (arm64-v8a and armeabi-v7a), targeting Android 15 with 16 KB page size support

## Download

- **Latest CI build:** open [Actions](https://github.com/AsukaDrv/NarutoSenki-V3/actions/workflows/android.yml), pick a successful run and download the `narutosenki-apk` artifact (GitHub sign-in required).
- **V2 releases:** [Google Drive](https://drive.google.com/drive/folders/1addvZRBvPBGDJtiLdzMWgd6C_qiVS3Lt?usp=sharing) or [Lanzou](https://naruto-senki-re.lanzoui.com/b0a3dddad) (mainland China)

## Build for Android

Requirements: JDK 17, Android SDK 35 and NDK `27.2.12479018`.

```bash
git clone https://github.com/AsukaDrv/NarutoSenki-V3.git
cd NarutoSenki-V3/projects/NarutoSenki/proj.android-studio
./gradlew :narutosenki:assembleRelease
```

The APK is written to `app/build/outputs/apk/release/`.

Linux, Windows and macOS build steps are in [Doc/README.md](Doc/README.md).

## Project layout

| Path (under `projects/NarutoSenki`) | Contents |
|---|---|
| `Classes/` | C++ gameplay code |
| `lua/` | UI and scripting |
| `mods/` | Lua mods |
| `Resources/` | Art, audio and maps |
| `proj.*/` | Platform projects |

## More documentation

- [Changelog](Doc/CHANGELOG_V3.md) (Indonesian)
- [Full guide](Doc/README.md) ([简体中文](Doc/README_ZH.md))

## Credits

Based on Naruto Senki by [Re](https://github.com/real-re/NarutoSenki-V2). This is an unofficial fan project; Naruto and its characters belong to their respective owners.
