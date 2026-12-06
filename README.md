 <!-- Put aimindseye-banner.svg at assets/banner.svg in this repo (aimindseye/aimindseye) -->
<p align="center">
<img src="https://raw.githubusercontent.com/aimindseye/aimindseye/main/aimindseye-banner.svg" alt="aimindseye. Embedded Rust, e-ink and wearables" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aimindseye/rustmix-wave"><img src="https://img.shields.io/badge/Flagship-Rustmix-F97316?style=for-the-badge&logo=rust&logoColor=white" alt="Rustmix"></a>
  <a href="https://github.com/vaachak-platform"><img src="https://img.shields.io/badge/Org-vaachak--platform-B45309?style=for-the-badge&logo=github&logoColor=white" alt="vaachak-platform"></a>
  <a href="https://github.com/sableos-project"><img src="https://img.shields.io/badge/Org-sableos--project-15803D?style=for-the-badge&logo=github&logoColor=white" alt="sableos-project"></a>
  <a href="https://github.com/piyushdaiya"><img src="https://img.shields.io/badge/Day%20job-piyushdaiya-0B1B33?style=for-the-badge&logo=github&logoColor=white" alt="piyushdaiya"></a>
</p>

# Hi, I'm Piyush 👋

This is my **maker and research account**. I build open firmware for e-ink and ESP32 devices in Rust, apps for reading and wearables, and documentation for devices that don't come with any.

By day I'm an AI strategy and financial-crime consultant. Find that work at [**piyushdaiya**](https://github.com/piyushdaiya) and [LinkedIn](https://www.linkedin.com/in/piyush-daiya/).

---

## 🦀 Flagship: Rustmix, open Rust firmware for e-paper devices

Rustmix is a family of Rust firmware and companion apps for e-ink readers and ESP32 boards. I treat the devices as products: reading, notes, calendar, dictionaries, games and remote control, not just a display demo.

| Project | Target hardware | What it is |
|---|---|---|
| [**rustmix-wave**](https://github.com/aimindseye/rustmix-wave) | Waveshare ESP32-S3 3.97" e-paper (SSD1677, 800×480) | Modular Rust and ESP-IDF firmware with a rotary-first shell: TXT/EPUB reader with TOC, bookmarks and per-book resume; voice notes with WAV recording and playback; native dictionary; calendar; RTC alarms; weather; Wi-Fi file-transfer portal; sensor-driven Lua games |
| [**rustmix-x4-firmware**](https://github.com/aimindseye/rustmix-x4-firmware) | Xteink X4 (ESP32-C3, SSD1677, 800×480) | A neutral open reader firmware with first-boot SD provisioning, Lua apps, custom fonts, dictionary shards, flashcards and sleep images. Includes properly shaped **Hindi, Sanskrit and Gujarati** EPUB rendering via host-prepared caches |
| [**rustmix-watch-remote**](https://github.com/aimindseye/rustmix-watch-remote) | Samsung Wear OS watch (Kotlin / Java) | A watch app that turns pages on Rustmix devices over a custom BLE GATT protocol (RRBP), validated end to end on TXT and EPUB readers |
| [**ESP32-S3-Touch-LCD-1.85C-Assistant**](https://github.com/aimindseye/ESP32-S3-Touch-LCD-1.85C-Assistant) | Waveshare ESP32-S3 1.85" round touch LCD | A compact round-screen assistant in Rust with home, weather, SD music, internet radio and settings pages; v1.1.0 stabilised radio playback with a PSRAM-backed stream buffer |

```mermaid
flowchart LR
    W["Wear OS watch<br/>rustmix-watch-remote"] -- "BLE GATT (RRBP)" --> R["rustmix-wave<br/>ESP32-S3 e-paper"]
    PC["Host tools<br/>Rustybuzz font and EPUB cache prep"] -- "SD card" --> X["rustmix-x4-firmware<br/>ESP32-C3 e-paper"]
    PC -- "dictionary and calendar packs" --> R
```

<details>
<summary><b>More about Rustmix Wave</b></summary>

- **Release channels:** a Wi-Fi build for transfer, weather and time sync, and a BLE build for the watch remote. They are separate because the ESP32-S3 shares one radio between Wi-Fi and Bluetooth LE, and the BLE build keeps page turning reliable.
- **Hardware used as product features:** PCF85063 RTC (alarms and wake), AXP2101 power management (battery, power-key gestures), SHTC3 temperature and humidity, QMI8658 IMU (tilt, shake and rotate events for Tilt Maze, Motion 2048 and Sokoban Tilt), ES8311 codec (voice notes), SD storage.
- **Safety by design:** the main task only orchestrates hardware. EPUB parsing, weather fetches, Lua loading and the transfer portal each run in bounded workers with fixed stack sizes. Lua apps never get raw SPI, I2C or network handles.
- **Engineering hygiene:** formatting, source-contract and host-test validation scripts, CI, ELF-only release bundles with checksums, and documented board and architecture contracts.

</details>

---

## 📚 Device research and documentation

| Project | What it is |
|---|---|
| [**rokid-ai-glasses**](https://github.com/aimindseye/rokid-ai-glasses) | An independent, unofficial community wiki for the display-free Rokid AI Glasses Style, with consumer, developer and research tracks. It publishes sanitized, labelled evidence from numbered test programs (RFCOMM lifecycle, a static Binder boundary study, Wi-Fi data-plane tests) and states what has *not* been proven. Not affiliated with Rokid |
| [**hisense-a9**](https://github.com/aimindseye/hisense-a9) | My most-starred repo: a practical guide for modifying the Hisense A9 e-ink phone, covering non-root tweaks, bootloader unlock, rooting, GSI and LineageOS, backup and restore, and stock-ROM recovery |

## 🏢 Organizations I run

- **[Vaachak Platform](https://github.com/vaachak-platform)**: an open-source, privacy-first reading ecosystem for e-ink and modern devices. Offline-first Android EPUB reader, encrypted zero-knowledge sync server, a shared-core Rust OS for ESP32 e-paper devices, and better Indian-language reading and TTS support.
- **[SableOS Project](https://github.com/sableos-project)**: an experimental privacy- and security-focused Android-compatible mobile OS with narrow privilege boundaries and separate touch-first and keyboard-first interaction profiles. Active device priorities are Zinwa Q25 and Q27, with the Pixel 7 as a frozen touch-first reference.

## ⚙️ Stack

<p>
  <img src="https://skillicons.dev/icons?i=rust,c,kotlin,java,py,bash,linux,androidstudio,githubactions&perline=9" alt="Rust, C, Kotlin, Java, Python, Bash, Linux, Android Studio, GitHub Actions">
</p>

**Firmware:** Rust (`no_std` and ESP-IDF) · ESP32-S3 · ESP32-C3 · SSD1677 e-paper · I2S audio · RTC, IMU and PMIC drivers · BLE GATT · Lua scripting
**Mobile and wearables:** Android · Wear OS · Kotlin · Java
**Tooling:** espflash · Cargo · host-side Rust and Python tooling · GitHub Actions · EDL, ADB and Magisk workflows
**Languages and scripts:** Hindi, Sanskrit and Gujarati text shaping (Rustybuzz) · Indian-language TTS support

## 🧭 How I build

- **Reference-quality docs.** User guide, architecture, board contract, smoke-test, release and known-issues files alongside the code.
- **Say what's proven.** Each README separates what has been validated on hardware from what is planned.
- **Open and respectful.** Unofficial projects are labelled as such. Raw logs, keys, device identifiers and proprietary binaries stay out of public repos.
- **Real devices.** Everything here runs on hardware I own, not just in a simulator.

## 🎯 Hardware I build for or with

Waveshare ESP32-S3 3.97" e-paper · Xteink X4 · Waveshare ESP32-S3 1.85" round touch LCD · Samsung Wear OS watches · Rokid AI Glasses Style · Hisense A9 · Boox and Kobo e-readers · Unihertz Titan 2 · Zinwa Q25 and Q27 · Pixel 7

## 🤝 Connect

Open an issue or discussion on any repo, or find me on [LinkedIn](https://www.linkedin.com/in/piyush-daiya/). Professional and consulting work lives at [**piyushdaiya**](https://github.com/piyushdaiya).

<sub>Custom firmware can brick devices. Everything here is provided as-is for learning and personal use, and I'm not affiliated with Waveshare, Xteink, Rokid, Hisense, Samsung or any other hardware vendor named above.</sub>
