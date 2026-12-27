# 🎬 KEK Cinema

Domácí multimediální centrum nové generace pro **Android TV / Google TV, Android mobily a tablety, Windows 10/11 (instalátor i portable), Samsung Smart TV (Tizen OS), Meta Quest 3, Linux i další Smart TV / iOS / macOS přes Web TV** — funguje **Standalone bez serveru** i s domácím **Synology NAS**.

[![KEK Cinema](https://img.shields.io/badge/KEK%20Cinema-v3.8.11%20(build%20106)-6366f1?style=for-the-badge)](https://github.com/kkarloss1986/kek-cinema/releases/tag/v3.8.11)
[![Web TV](https://img.shields.io/badge/🌐%20Web%20TV%20(bez%20instalace)-tv.kekcinema.workers.dev-0ea5e9?style=for-the-badge)](https://tv.kekcinema.workers.dev)
[![Zpětná vazba](https://img.shields.io/badge/🐛%20Nahlásit%20chybu%20%2F%20Návrh-tv.kekcinema.workers.dev%2Ffeedback-8b5cf6?style=for-the-badge)](https://tv.kekcinema.workers.dev/feedback)

---

## 📦 Kterou verzi stáhnout (podle OS a zařízení)

| Soubor ke stažení | Vhodné OS / zařízení | Velikost | Doporučení |
| :--- | :--- | :---: | :--- |
| [**`🌐 KEK Cinema Web TV`**](https://tv.kekcinema.workers.dev) | **Smart TV bez Androidu (Samsung Tizen, LG webOS, Hisense VIDAA), iPhone/iPad, macOS, Linux** | 0 MB | ⭐ **Okamžité spuštění v prohlížeči bez instalace** |
| [**`KEK-Cinema-AndroidTV-armv7.apk`**](https://github.com/kkarloss1986/kek-cinema/releases/download/v3.8.11/KEK-Cinema-AndroidTV-armv7.apk) | **Android TV / Google TV (32-bit ARM)**<br>Xiaomi TV Box S (1./2. gen), Chromecast s Google TV, Sony / Philips / TCL / Thomson, Fire TV | ~41 MB | ⭐ **Nejlepší volba pro většinu Android TV boxů a televizí** |
| [**`KEK-Cinema-Android-arm64.apk`**](https://github.com/kkarloss1986/kek-cinema/releases/download/v3.8.11/KEK-Cinema-Android-arm64.apk) | **Android mobily, tablety, 64-bit Android TV & Meta Quest 3**<br>Samsung, Xiaomi, Pixel, Nvidia Shield TV Pro, Xiaomi TV Box S 3. gen, Meta Quest 3 | ~43 MB | ⭐ **Nejlepší volba pro moderní mobily, tablety, výkonné TV boxy a Meta Quest 3** |
| [**`KEK-Cinema-Android.apk`**](https://github.com/kkarloss1986/kek-cinema/releases/download/v3.8.11/KEK-Cinema-Android.apk) | **Jakýkoli Android (univerzální balíček)** | ~114 MB | Použij, pokud si nejsi jistý architekturou zařízení |
| [**`KEK-Cinema-Setup.exe`**](https://github.com/kkarloss1986/kek-cinema/releases/download/v3.8.11/KEK-Cinema-Setup.exe) | **Windows 10 / Windows 11 (64-bit)** | ~26 MB | ⭐ **Plnohodnotný český instalátor** (Start menu, plocha, čistá odinstalace) |
| [**`KEK-Cinema-Windows.zip`**](https://github.com/kkarloss1986/kek-cinema/releases/download/v3.8.11/KEK-Cinema-Windows.zip) | **Windows 10 / Windows 11 (64-bit — Portable)** | ~34 MB | Přenosná verze bez instalace — stačí rozbalit a spustit `nas_cinema_app.exe` |
| [**`KEK-Cinema-Samsung-Tizen.wgt`**](https://github.com/kkarloss1986/kek-cinema/releases/download/v3.8.11/KEK-Cinema-Samsung-Tizen.wgt) | **Samsung Smart TV (Tizen OS 4.0+)** | ~0,1 MB | ⭐ **Nativní Tizen aplikace** (AVPlay 4K HDR) — [návod k instalaci](https://github.com/kkarloss1986/kek-cinema/blob/main/tizen-tv/NAVOD_SAMSUNG_TV.md) |
| [**`KEK-Cinema-Linux-x64.deb`**](https://github.com/kkarloss1986/kek-cinema/releases/download/v3.8.11/KEK-Cinema-Linux-x64.deb) | **Linux (Ubuntu / Debian / Linux Mint / Pop!_OS — x64)** | ~11 MB | ⭐ **Plnohodnotný instalační balíček** (ikona v menu aplikací + automatické závislosti) |
| [**`KEK-Cinema-Linux-x64.tar.gz`**](https://github.com/kkarloss1986/kek-cinema/releases/download/v3.8.11/KEK-Cinema-Linux-x64.tar.gz) | **Linux (Arch / Fedora / SteamOS / univerzální — x64)** | ~14 MB | Přenosný archiv — stačí rozbalit a spustit `./run-kek-cinema.sh` |
| [**`KEK-Cinema-IMAX-Dark-8K.png`**](https://github.com/kkarloss1986/kek-cinema/releases/download/v3.8.11/KEK-Cinema-IMAX-Dark-8K.png) / [**`Dim-8K.png`**](https://github.com/kkarloss1986/kek-cinema/releases/download/v3.8.11/KEK-Cinema-IMAX-Dim-8K.png) | **Meta Quest 3 (VR kinosál)** | ~22–27 MB | Fotorealistické 8K 360° IMAX prostředí z Blenderu |

### 🌐 Přehled podpory operačních systémů

| Operační systém | Podpora | Jak používat |
| :--- | :---: | :--- |
| **Android TV / Google TV** | ✅ Nativní aplikace | Nainstaluj `KEK-Cinema-AndroidTV-armv7.apk` (nebo `arm64`) |
| **Android (mobil / tablet)** | ✅ Nativní aplikace | Nainstaluj `KEK-Cinema-Android-arm64.apk` |
| **Windows 10 / 11 (64-bit)** | ✅ Nativní instalátor | Spusť `KEK-Cinema-Setup.exe` (nebo portable `KEK-Cinema-Windows.zip`) |
| **Samsung Smart TV (Tizen OS)** | ✅ Nativní `.wgt` + Web TV | Nainstaluj `KEK-Cinema-Samsung-Tizen.wgt` ([návod](https://github.com/kkarloss1986/kek-cinema/blob/main/tizen-tv/NAVOD_SAMSUNG_TV.md)) nebo otevři [Web TV](https://tv.kekcinema.workers.dev) |
| **Meta Quest 3 (Horizon OS)** | ✅ Nativní APK + 8K VR sály | Nainstaluj `KEK-Cinema-Android-arm64.apk` v Theater Mode + volitelně 8K 360° IMAX prostředí |
| **Linux (x64)** | ✅ Nativní aplikace | Nainstaluj `sudo apt install ./KEK-Cinema-Linux-x64.deb` (Ubuntu/Debian/Mint) nebo rozbal `KEK-Cinema-Linux-x64.tar.gz` (Arch/Fedora/SteamOS) |
| **macOS / iOS / LG webOS / Hisense** | 🌐 Web TV (PWA) | Otevři [**`https://tv.kekcinema.workers.dev`**](https://tv.kekcinema.workers.dev) |

---

## 💬 Zpětná vazba & Hlášení chyb
Narazil/a jsi na chybu nebo máš nápad na vylepšení? Naskenuj QR kód v **⚙️ Systém → Nastavení** nebo otevři [**formulář zpětné vazby (s možností přiložit fotku)**](https://tv.kekcinema.workers.dev/feedback).

---
← [Zpět na přehled všech aplikací (kkarloss1986/repo)](https://github.com/kkarloss1986/repo)