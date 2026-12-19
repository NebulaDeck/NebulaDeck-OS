<div align="center">
  <img src="media/nebuladeck-logo.png" alt="NebulaDeck OS" width="128" />
  <p><b>🌐 Language / Idioma:</b> <a href="README.md">🇪🇸 Español</a> · <a href="README.en.md"><b>🇺🇸 English</b></a> · <a href="README.pt.md">🇧🇷 Português</a></p>
  <h1>NebulaDeck OS — Cross-Platform Retro Gaming Console</h1>
  <p><b>Play classics &amp; 3D Pinball on Windows PC &amp; Android · 75,340+ Cloud Titles across 46 Systems · Official Announcements · 60 FPS Voice Netplay · PC ↔ Mobile Cloud Cross-Save</b></p>

  <p>
    <a href="https://github.com/NebulaDeck/NebulaDeck-OS/releases/latest">
      <img src="https://img.shields.io/badge/Release-v5.3.1%20(Build%20527)-2563eb?style=for-the-badge" alt="Release v5.3.1" />
    </a>
    <a href="https://www.virustotal.com/gui/file/6b93aed5813a8459758474317dcb8e7b207047fe0957ba833ed01746e734103d">
      <img src="https://img.shields.io/badge/VirusTotal-SHA--256%20Verified-10b981?style=for-the-badge" alt="VirusTotal Verified" />
    </a>
    <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0ea5e9?style=for-the-badge" alt="Windows 10/11 x64" />
    <img src="https://img.shields.io/badge/Android-8.0%E2%80%9315%20ARM64%20%26%20TV-22c55e?style=for-the-badge" alt="Android ARM64 & TV" />
    <img src="https://img.shields.io/badge/Online%20Netplay-60%20FPS%20%2B%20Voice-f59e0b?style=for-the-badge" alt="Online 60 FPS + Voice" />
  </p>

  <p>
    <a href="https://nebuladeck.novuxia.com/en">🌐 <b>Official Website &amp; 1-Click Download</b></a> ·
    <a href="https://nebuladeck.novuxia.com/?free=1">🎁 <b>Create Free Account (48h PRO Welcome Pass)</b></a> ·
    <a href="https://github.com/NebulaDeck/NebulaDeck-OS/releases/latest">⬇️ <b>Download from GitHub Releases</b></a> ·
    <a href="https://www.youtube.com/@NebulaDeck">▶️ <b>YouTube Tutorials</b></a> ·
    <a href="https://t.me/+p2iGVcWH9OplZTgx">✈️ <b>Telegram Community</b></a>
  </p>
</div>

---

## 🎮 What is NebulaDeck OS?

**NebulaDeck OS (`v5.3.1`)** turns your **Windows 10/11 PC** and your **Android phone, tablet, handheld or Android TV** into a unified retro gaming &amp; 3D Pinball console **with zero manual core setup**, ready out of the box for Xbox, PlayStation, generic Bluetooth controllers, or ergonomic touch controls.

This official repository distributes **verified compiled installers, documentation, and hashes only**. It does not contain proprietary backend source code, and **does not include or distribute ROMs, BIOS, or console encryption keys**.

---

## ✨ Key Features

### 1. ☁️ Cloud Library (75,340+ Titles across 46 PC / 40 Android Systems + Gameplay Video Previews)

Download titles &amp; 3D Pinball tables in **1 click** on Windows PC or queued sequential downloads on Android with real-time MB/s progress and automatic HD box art. Preview real gameplay videos before downloading across **46 systems**:

<p align="center">
  <img src="media/gif_01_tienda.gif" alt="NebulaDeck OS Cloud Store" width="600" />
</p>

| Era / Family | Supported Systems | Integrated Engines |
| :--- | :--- | :--- |
| **Arcade & 3D Pinball** | Arcade (`MAME` / `FBNeo`), Neo Geo, **Future Pinball 3D**, **Visual Pinball**, Sega Model 2/3, NAOMI, Atomiswave | RetroArch x64 / ARM64 (`fbneo`, `mame2003_plus`), Future/Visual Pinball, Flycast |
| **8 / 16 / 32-Bit & Home PC** | NES, SNES, N64, Mega Drive, Master System, Game Gear, Mega-CD, 32X, **Sega Saturn**, **Commodore 64**, **Amiga 500**, **MS-DOS**, **ScummVM**, MSX1, ZX Spectrum, Amstrad CPC, PC Engine/CD, Atari | Native Libretro 60 FPS (`vice`, `puae`, `dosbox_pure`, `yabasanshiro`, `beetle_saturn`, `scummvm`) + CRT shaders |
| **Handhelds** | Game Boy, GBC, GBA, Nintendo DS, **Nintendo 3DS** (live `.cia → .cxi` decryption), **PSP**, Atari Lynx, Neo Geo Pocket Color, WonderSwan Color | Gambatte, mGBA, melonDS, Citra/Azahar, PPSSPP |
| **3D / Disc Systems** | **PlayStation 1** (`2x HD`), **PlayStation 2**, **PlayStation 3**, **Dreamcast**, **GameCube**, **Nintendo Wii**, **Wii U**, **Nintendo Switch** | PCSX2 / NetherSX2, DuckStation, SwanStation, RPCS3, Flycast, Dolphin, Cemu, Eden / Ryujinx |

---

### 2. 🌐 Cross-Platform 60 FPS Online Netplay (`PC ↔ Android`) + 🎙️ Built-in Voice Chat (`87ms`)

- Play co-op or versus between **Windows PC and Android** (Arcade, SNES, Mega Drive, PS1, N64, Dreamcast) **without router port-forwarding** or manual VPN setup.
- **Built-in Voice Chat (no Discord required):** hardware Acoustic Echo Cancellation + Noise Suppression (`87ms` G.711 voice packets), with an in-game HUD indicator showing who is speaking.
- **1-Tap WhatsApp Room Invite:** share your 2P room link straight from the pause menu or Community tab so your friend joins directly.
- **Hot-Switch Solo to Online:** open a Netplay room from inside an active solo match without restarting.

---

### 3. 💾 Automatic `PC ↔ Mobile` Cloud Cross-Save (*Time-Machine*)

<p align="center">
  <img src="media/gif_03_cross_save.gif" alt="Automatic Cloud Cross-Save PC and Android" width="600" />
</p>

- Start playing on your **Windows PC** and continue from the exact same save on your **Android device** (and back), keeping up to **5 rolling cloud backups**.
- **Mirror `PC ↔ Android` Library Sync:** new first-class **`📱 On my Android`** (PC) and **`💻 On my PC`** (Android) tabs with **`⬇️ Download All`** and automatic post-download cloud sync.
- **1-Tap 3D Emulator & Firmware Center:** auto-configures PPSSPP, Dolphin, DuckStation, NetherSX2, and Eden Switch (including **Wi-Fi PC → Android Switch Firmware sync** and Handheld SPIR-V profiles).

---

### 4. 📡 NebulaStream, Zero-OBS Livestreaming, Pastel Daylight / OLED 120 FPS UI & Social Arena

<p align="center">
  <img src="media/gif_02_pastel_live.gif" alt="Pastel Daylight, OLED Dark 120 FPS & Livestreaming" width="600" />
</p>

- **📡 NebulaStream (`PC → Android` 60 FPS):** stream heavy PC emulators (Switch, PS2, PS3, Wii U) to your Android over Wi-Fi without using phone storage.
- **📺 1-Click Livestreaming (No OBS needed):** stream straight to **YouTube Live, Twitch, TikTok Live, or Kick** from PC or Android (strict `2.0s` keyframes + synced audio on `144Hz` displays).
- **☀️ Pastel Daylight & 🌙 Obsidian OLED (60/120 FPS):** zero-blur UI built for touch (`Stick+D-Pad`), **Bluetooth/USB gamepads, and Android TV**, featuring **`🔥 Top Community`** picks and vibrant full-color **`🎬`** gameplay previews even on locked trial cards.
- **👥 Gamer Community, Official 📢 Announcements with Clickable Links & Trophy Arena:** customizable gamer profiles, live online friends list, admin-broadcast **📢 Anuncios** channel with live popups, smart CTA buttons (YouTube, Telegram, web) and emoji reactions, plus 6-channel cross-platform chat and weekly leaderboards.

---

## 🎬 1-Minute Official YouTube Tutorials

Click any thumbnail below to open the walkthrough directly on our YouTube channel [`@NebulaDeck`](https://www.youtube.com/@NebulaDeck):

| Tutorial 1 · Cloud Library & Video Previews | Tutorial 2 · 1-Click PS2, Switch, PS3 & Wii U Setup |
| :---: | :---: |
| [<img src="media/tut_01_tienda.jpg" alt="NebulaDeck Cloud Store Tutorial" width="400" />](https://www.youtube.com/watch?v=uvLrADGaWTU)<br/>[**▶ Watch Tutorial 1: +64,800 Games & Previews (0:59) ↗**](https://www.youtube.com/watch?v=uvLrADGaWTU) | [<img src="media/tut_02_config.jpg" alt="NebulaDeck 1-Click Emulator Setup" width="400" />](https://www.youtube.com/watch?v=B4mNO_NXWVo)<br/>[**▶ Watch Tutorial 2: 1-Click PS2 / Switch / PS3 (1:05) ↗**](https://www.youtube.com/watch?v=B4mNO_NXWVo) |
| **Tutorial 3 · PC ↔ Android Netplay with Voice Chat** | **Tutorial 4 · PC ↔ Mobile Cross-Save & CRT Filters** |
| [<img src="media/tut_03_online_voz.jpg" alt="PC and Android Online Netplay Tutorial" width="400" />](https://www.youtube.com/watch?v=y1uFibcQ8-0)<br/>[**▶ Watch Tutorial 3: 2P Online + Voice Chat (1:09) ↗**](https://www.youtube.com/watch?v=y1uFibcQ8-0) | [<img src="media/tut_04_cross_save.jpg" alt="Cross-Save and CRT Tutorial" width="400" />](https://www.youtube.com/watch?v=c_JYfUB7e4k)<br/>[**▶ Watch Tutorial 4: Cloud Cross-Save & CRT (0:58) ↗**](https://www.youtube.com/watch?v=c_JYfUB7e4k) |

- 🛒 **Download & Activation Guide:** [Watch on YouTube ↗](https://www.youtube.com/watch?v=OgyWU1fTTcE)
- 🔔 **Subscribe:** [`@NebulaDeck` on YouTube ↗](https://www.youtube.com/@NebulaDeck?sub_confirmation=1)

---

## 📸 Real App Screenshots (Windows PC & Android)

| Windows 10/11 PC Library | PC ↔ Android Community & Online Arena |
| :---: | :---: |
| <img src="media/pc_library.jpg" alt="NebulaDeck PC Library" width="420" /> | <img src="media/pc_store_covers.jpg" alt="NebulaDeck Social Arena" width="420" /> |

| Android Console (`My PC` + `Cloud Store`) | 2P Online on Android (`P1 Waiting for P2`) | 1-Tap 3D Auto-Configurator | 1-Click Livestream & Arena |
| :---: | :---: | :---: | :---: |
| <img src="media/android_console.jpg" alt="NebulaDeck Android Console" width="190" /> | <img src="media/android_netplay.jpg" alt="Android 2P Online" width="230" /> | <img src="media/android_autoconfig.jpg" alt="Android Auto-Configurator" width="190" /> | <img src="media/android_stream.jpg" alt="Android Livestreaming" width="190" /> |

---

## 🛡️ Safe Install, VirusTotal Verification & `SHA-256` Checksums

Because NebulaDeck OS is a multi-emulator frontend with cloud downloads and external emulator integration, **it is distributed outside Google Play Store**. Verify every binary before installing:

### 🔍 Verified VirusTotal Report & Official Hashes (`v5.3.1 · Build 527`)

- **Public VirusTotal Scan (Google):** [View Public Report ↗](https://www.virustotal.com/gui/file/6b93aed5813a8459758474317dcb8e7b207047fe0957ba833ed01746e734103d)

| Official Release File (`v5.3.1 Build 527`) | Exact Size | `SHA-256` Checksum |
| :--- | :---: | :--- |
| **`NebulaDeck_Android_v5.3.1.apk`** *(Signed APK v2+v3)* | `15,793,380` B | `6b93aed5813a8459758474317dcb8e7b207047fe0957ba833ed01746e734103d` |
| **`NebulaDeck_PC_v5.3.1_Installer.zip`** | `7,242,991` B | `772f095898f2f903f74d0703e9e78a112bc4c8af69df907a9cec1502bd1f0099` |

### 📱 Android Installation Steps (Play Protect Notice)
1. **Create a free account** at [nebuladeck.novuxia.com](https://nebuladeck.novuxia.com/?free=1) (includes 3 free games forever + a 48h PRO Welcome Pass to try 3 additional titles from any system).
2. Download **`NebulaDeck_Android_v5.3.1.apk`** using Chrome (avoid in-app browsers inside Facebook/Instagram).
3. **Google Play Protect prompt:** like any sideloaded APK outside Play Store, Android displays a standard warning. Do **not** tap *"Got it"* → tap **`More details ⌄`** → **`Install anyway`**.

### 🖥️ Windows 10 / 11 PC Installation
1. Download and extract **`NebulaDeck_PC_v5.3.1_Installer.zip`**.
2. Run **`Instalar NebulaDeck.exe`** (if SmartScreen appears, click **`More info → Run anyway`**).

---

## 🔒 Transparent Android Permissions (`AndroidManifest.xml`)

| Android Permission | Purpose |
| :--- | :--- |
| **Internet / Wi-Fi / Network State** | Cloud catalog, 2P Online rooms, LAN PC sync, and Cloud Cross-Save |
| **Storage (`/NebulaDeck/`)** | Saving downloaded ROMs, cover art, emulator configs, and save files |
| **Notifications & Foreground Service** | Real-time `MB/s` download queue and livestreaming service |
| **Microphone** *(optional, user-triggered)* | Built-in Netplay voice chat and live broadcasts |
| **Request Install Packages** | 1-tap assisted installation of open-source 3D emulators (PPSSPP, Dolphin, DuckStation, etc.) |

> **What NebulaDeck NEVER requests:** zero access to your **Contacts, SMS, Call Logs, Camera, or GPS Location**.

---

## ⚖️ Legal Notice

- This public repository provides official release binaries, documentation, screenshots, and checksums for **NebulaDeck OS**.
- NebulaDeck **never bundles or distributes copyrighted ROMs, BIOS files, or decryption keys**.
- Official portal & community: **[nebuladeck.novuxia.com](https://nebuladeck.novuxia.com)** · **[Telegram Community](https://t.me/+p2iGVcWH9OplZTgx)**
