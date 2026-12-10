🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Media Server

### Your own media center at home.

*Movies, series, music and audio books from your own server, on every screen in the house.* ⚡

![Platform](https://img.shields.io/badge/Platform-Linux_|_Windows-0078D6) ![License](https://img.shields.io/badge/License-Trial_14_days-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-media-server/)

---

## 📖 About GLX Media Server

### Your media library, at your home

GLX Media Server turns your folders of films, series, music and audio books into a clear media library with covers, descriptions and resume playback. Everything runs on your own device in your home network, without a cloud and without a third-party account. Your files are only read, never changed.

### The GLX Media family

The main program is GLX Media Server. It runs at your home and manages libraries, covers, users and resume playback. With a GLX Media Server you can use GLX Media Windows for the PC, GLX Media Android TV for the TV, GLX Media Smartphone for your phone and GLX Remote as a remote control, all free of charge. On iPhone and iPad you install GLX Media as a web app on the home screen via Safari. Whatever you change on one device shows up on all others right away. For TVs without any server there is the standalone app GLX Media TV One.

### Views based on your folders

GLX Media shows your collection just the way you sorted it on the drive or NAS. Collection folders such as "Audio books" can be split automatically, so every series becomes its own library. You arrange libraries in main sections such as audio books, series or videos, nested if you like. The library type "Automatic" detects films, series, music and audio books per subfolder.

### Automatic or hand-picked covers

If a folder contains a picture, GLX Media uses it. Otherwise it fetches covers and descriptions for films and series from TMDB and for music and audio books from iTunes and Deezer, and only when title and year really match. For libraries, folders and main sections you can pick the cover yourself. The tile size can be set for each page separately.

### Resume and markers

GLX Media remembers for every user where they stopped and marks watched episodes as done. In the player you set a marker at your favourite spot. On the next start GLX Media asks whether you want to resume, start from the marker or play from the beginning.

### Plays almost everything

Videos a device cannot play itself, for example MKV, HEVC or AVI, are converted on the fly by the server with ffmpeg. Music and audio books keep playing in their own player bar while you browse the library.

### New player controls

The player controls are slim and show clear icons only: previous title, rewind, play or pause, fast forward and next title. Below you see position, remaining time and total running time. The title only appears when you pause. Repeat and shuffle are switched with a single button.

### D-pad like Kodi

While a film is playing, left and right rewind and fast forward, up and down jump 10 minutes forward or back, without any menu.

### GLX Remote: your phone as a remote control

GLX Remote turns your phone into a remote control for your TVs with GLX Media: d-pad, touchpad, keyboard, playback keys and jumps straight to your libraries. For Android there is the GLX Remote app. On the iPhone you open the remote address in Safari, tap Share and then "Add to Home Screen".

### For the whole family

Create administrators and normal users and decide for each one which libraries they see. Children can do without a password if you like. When signing in you choose your profile with a profile picture. TVs and PCs are signed in comfortably with your phone via QR code, and under "My devices" you sign out each device separately.

### Easy setup

The setup EXE for Windows guides you step by step: set up GLX Media on this PC, bring it to a Linux server or Raspberry Pi via SSH, or create its own container on Proxmox. The wizard finds your media folders and network drives by itself and updates an existing installation without losing users and libraries.

### Remote access and protection

Under Administration › Remote access a wizard guides you through your own address, DNS and a reverse proxy with HTTPS. After wrong passwords only the device concerned is locked, not your whole account.

### Overview and handling

A dashboard shows current playback, tasks and the log. Folder monitoring detects new files by itself. Plus favourites, an A–Z bar, 12 GLX designs, 10 icon sets, German and English and built-in help. GLX Media installs updates at the push of a button or automatically when nothing is playing.

### Trial and activation

You can try GLX Media Server free for 14 days with all features. After that, playback needs a subscription for 2.99 euros a month or 29.99 euros a year, and your libraries, users and settings are kept. After purchase you receive a GLX token by email, which you enter under Administration › Licence & Update. GLX Media Windows, GLX Media Android TV, GLX Media Smartphone and GLX Remote are free.

---

## 📸 Overview & Screenshots

### 1️⃣ Music library

<p align="center"><img src="screenshots/01-music.jpg" alt="Music library" width="850"></p>

### 2️⃣ Audio books

<p align="center"><img src="screenshots/02-audio-books.jpg" alt="Audio books" width="850"></p>

---

## ✨ Features

- 🚀 **Your own server:** Runs on a Proxmox container, Linux server, Raspberry Pi or Windows PC.
- 🧩 **All media in one place:** Movies, series, music and audio books with covers and descriptions.
- ⚙️ **Folder view:** Browse your library by folders, just like on the hard drive.
- 🔒 **Resume anywhere:** Stop on the TV and continue on the PC at the same spot.
- 📂 **Free apps:** GLX Media Windows and GLX Media Android TV are free companion apps.
- ⚡ **Phone as remote:** GLX Remote turns your Android phone into a remote control.
- 🎨 **iPhone web app:** Install GLX Media on the iPhone as a web app via Safari.
- 🌍 **Two languages:** German and English.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

### 🔗 How the GLX Media programs work together

GLX Media Server is the heart of GLX Media. It reads your media folders, fetches covers, manages users and remembers where everyone stopped. The other programs simply show what is on the server.

```mermaid
flowchart LR
    S["💠 GLX Media Server<br/>Libraries · Covers · Users · Continue watching"]
    W["🖥️ GLX Media Windows"] <--> S
    T["📺 GLX Media Android TV"] <--> S
    B["🌐 Browser and iPhone web app"] <--> S
    R["📱 GLX Remote"] -- keys --> S
    S -- keys --> T
    O["📺 GLX Media TV One<br/>Server runs inside the TV"]
```

| Program | Runs on | Job | Price |
|---|---|---|---|
| 💠 **GLX Media Server** | Windows PC, Linux server, Raspberry Pi, Proxmox container | Main program: libraries, covers, users, continue watching, conversion with ffmpeg | 14-day trial, then 2.99 euros a month or 29.99 euros a year |
| 🖥️ **GLX Media Windows** | Windows 10 and 11 (64-bit) | Own window for the server, no browser needed | free |
| 📺 **GLX Media Android TV** | Android TV and Google TV from Android 6 | TV app with GLX Player (VLC playback engine) | free |
| 📺 **GLX Media TV One** | Android TV and Google TV from Android 6 | The same GLX Media Server runs built into the TV, reads USB and FritzBox NAS | 14-day trial, then 19.99 euros once |

- 🔄 **One account for everything:** libraries, covers, favourites, watched episodes and continue watching are stored on the server. Start on the PC, continue on the TV. Only the view, such as tile size, is kept by each device.
- 🔎 **Finding the server:** GLX Media Windows scans your home network for servers on port 8420, the TV app searches by itself too. Recently used servers are listed.
- 📷 **Sign in with your phone:** TV and PC show a QR code, you confirm on the phone. "My devices" lets you sign out each device separately.
- 🎨 **Same look everywhere:** the 12 designs and 10 icon sets you pick in your account apply in the browser, in GLX Media Windows and in the TV app.
- 📱 **Phone as remote:** GLX Remote sends keys, text and jumps through the server to the TV app.
- 🔑 **One licence:** only the server is paid. GLX Media Windows, GLX Media Android TV, GLX Media Smartphone and GLX Remote are free.
- 📺 **Without a server:** GLX Media TV One brings the server part along and runs on the TV alone. If you have a GLX Media Server, use the free GLX Media Android TV app.

### 📚 Library types

| Type | How GLX Media reads the folders |
|---|---|
| 🎬 **Movies** | Every video file is a movie, e.g. `Name (Year).mkv`. Multi-part movies such as `Movie-cd1.mkv`, `Movie part2.mkv` are combined. |
| 📺 **Shows** | `Show/Season 1/Episode.mkv` or `SxxEyy` in the file name, season folders like "Staffel", "Season", "Specials" |
| 🎵 **Music** | `Artist/Album/Track.mp3` |
| 🎧 **Audio plays** | `Series/Episode/Track.mp3`, also audiobooks, podcasts and children's songs |
| ✨ **Automatic** | Detects movies, shows, music and audio plays per subfolder, ideal for mixed folders |

Libraries are grouped in main folders in the side menu, nested if you like. Collection folders such as "Audio plays" can be split into one library per series. Bulk actions for several libraries: delete, move, change type, scan, delete duplicate libraries. Your files are only read, never changed.

<details>
<summary>🎞️ Supported file formats (20 video, 22 audio, 4 subtitle)</summary>

| Area | Extensions |
|---|---|
| 🎬 **Video** | `.mkv` `.mp4` `.m4v` `.avi` `.mov` `.webm` `.ts` `.m2ts` `.mts` `.wmv` `.mpg` `.mpeg` `.m2v` `.vob` `.divx` `.flv` `.3gp` `.ogv` `.asf` `.rmvb` |
| 🎵 **Audio** | `.mp3` `.flac` `.m4a` `.m4b` `.aac` `.ogg` `.oga` `.opus` `.wav` `.wma` `.alac` `.aiff` `.aif` `.ape` `.wv` `.mka` `.dsf` `.dff` `.mpc` `.mp2` `.spx` `.tta` |
| 💬 **Subtitles** | Files next to the video: `.srt` `.vtt` `.ass` `.ssa` (e.g. `Movie.en.srt`), plus text subtitles inside the video file |

Whatever a device cannot play itself, for example MKV with DTS audio, HEVC or AVI, the server converts with ffmpeg while playing.

</details>

### 🖼️ Covers and descriptions

- 📁 **Picture in the folder:** `cover.jpg`, `folder.jpg`, `poster.jpg` or `filename.jpg` come first.
- 🎬 **TMDB:** covers and descriptions for movies and shows with a free TMDB key, with a "Check" button.
- 🍏 **iTunes and Deezer:** covers for movies, shows, music and audio plays, even without a key.
- 🎞️ **Still from the video:** for movies without a picture.
- ✋ **Choose yourself:** "Identify" and "Choose cover" per item, own covers for libraries, folders and main folders.
- 📊 **Overview:** the "Covers" column shows per library how many covers come from TMDB, iTunes/Deezer, the folder, a video still, and how many are missing.

### ▶️ GLX Player

| Feature | Options |
|---|---|
| 🔊 **Audio track** | all audio tracks of the file with language and format |
| 💬 **Subtitles** | from the file or a file next to it, or off |
| 🖼️ **Picture format** | Original, Fill (zoom), Stretch, 16:9, 16:10, 4:3, 21:9 |
| 📶 **Quality** | Automatic (limited on the go), Original, High (8 Mbit/s, 1080p), Medium (4 Mbit/s, 720p), Low (2 Mbit/s, 540p) |
| 📍 **Marker** | set marker, jump to marker, delete marker |
| 🔁 **Playback** | repeat and shuffle with one button, playlist, next episode |
| 🎛️ **Control bar** | top or bottom, volume, full screen |

- ⌨️ **Keys:** Space or OK = pause, ← back 10 seconds, → forward 30 seconds, F = full screen, Esc or Back = close.
- 🎮 **D-pad like Kodi:** left and right to seek, up and down jump 10 minutes.
- ⏯️ **Continue watching:** next time GLX Media asks: continue, from the marker or from the start.
- 🎵 **Music and audio plays:** keep playing in their own player bar while you browse.

### 👨‍👩‍👧 Users, devices and security

- 👤 **Administrators and normal users**, each with their own profile picture and library access.
- 🧒 **Children without a password**, if you set it up that way.
- 📷 **QR sign-in** for TVs and PCs, "My devices" to sign out single devices.
- 🔒 **Lock only the device:** after wrong passwords only that device is locked, not your account.
- 🌐 **Remote access wizard:** own address, DNS, reverse proxy with HTTPS and a check button. Without it, only at home or via VPN.

### 📱 GLX Remote: a remote you lay out yourself

Open the remote in your phone's browser (for example in GLX Browser, Chrome, Edge, Firefox or Safari), add it to the iPhone home screen as a web app, or use the GLX Remote app for Android. You lay out pages and buttons yourself; editing only works with a double tap.

<details>
<summary>11 button types</summary>

| Button type | What it does |
|---|---|
| Key | send a remote key |
| Jump to | jump straight into a library |
| Send text | send text to the TV |
| Open remote page | go to another page of the remote |
| D-pad | round D-pad with OK |
| Touchpad | swipe like on a laptop |
| Keyboard field | input field on the remote |
| Open phone keyboard | bring up the phone keyboard |
| Box | frame around several buttons |
| Harmony Hub | start an activity or device of a Logitech Harmony Hub at home, no internet and no Logitech account needed |
| Nothing | empty space |

</details>

### 🎨 Designs and icon sets

| 12 designs | 10 icon sets |
|---|---|
| GLX Neon · Dark · Light · OLED · Ocean · Forest · Sunset · Ruby · Sand · Lavender · Silver Shell · Contrast | GLX Glass · Fluent 3D · Fluent Flat · Flat Color · Material · Phosphor Duo · Tabler Line · Neon · Metal · Colourful |

Drop-down lists, checkboxes, sliders and number fields follow every design. View per library and user: folders or all, tiles or list, cover size, picture shape, spacing, sorting (title A–Z, newest first, year), plus favourites and an A–Z bar.

### ⚙️ Settings at a glance

📊 Dashboard (current playback, tasks, log) · 🎨 Design & icons · 🗂 View · 📺 TV & covers (size on the TV 60 to 120 %, margin, cover size) · ✨ Screensaver (in the TV app) · 📱 Remote · 📁 Libraries · 👤 Accounts · ⚙ General (TMDB key, data fetched from the internet) · 🌐 Remote access · ☁️ GLX Cloud · 🔑 Licence & update · ❓ Help

### 🛠️ Setup and operation

| Way | How |
|---|---|
| 🪟 **This Windows PC** | start with sign-in or as a Windows service |
| 🐧 **Linux via SSH** | Raspberry Pi, vServer, Debian or Ubuntu |
| 🧱 **Proxmox** | the wizard creates a new container itself |
| 🧰 **Without the wizard** | `start-windows.cmd` or `sudo sh install-linux.sh [--port 8420]` |

- 📦 The setup wizard downloads Node.js and ffmpeg itself, finds media folders and network drives, and updates an existing installation without losing users and libraries.
- 🌐 Reachable in the browser at `http://<computer>:8420` (port can be changed), for example in GLX Browser, Chrome, Edge, Firefox or Safari.
- 👀 Folder watching picks up new files by itself.
- ⬇️ Daily update check, install with one click or automatically while nothing is playing.
- ☁️ **GLX Cloud:** Media can be installed as a module in GLX Cloud and linked with a pairing code. Design and icons then come from the cloud.
- 🔑 **Licence:** without internet a valid licence keeps working for 14 days. If the licence server is briefly unavailable, the licence stays valid.
- 🌍 **Languages:** German and English. Built-in help with 12 chapters.
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- Linux server, Proxmox LXC container, Raspberry Pi or Windows PC
- Your media files on a local drive or network share

---

## 🧪 Trial & License

14 days free with all features, then 2.99 EUR per month or 29.99 EUR per year from [glx-tools.de](https://glx-tools.de).

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-media-server/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX Media Server belongs to these GLX program groups:

**GLX Media** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-media&type=repositories)
- [GLX Media Windows](https://github.com/Dreamdancer100/GLX-Media-Windows) – Windows client for GLX Media Server
- [GLX Media Android TV](https://github.com/Dreamdancer100/GLX-Media-Android-TV) – Android TV / Google TV app for GLX Media Server
- [GLX Media TV One](https://github.com/Dreamdancer100/GLX-Media-TV-One) – standalone media library for Android TV, no server needed

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
