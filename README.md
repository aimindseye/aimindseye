<p align="center">
  <img src="https://raw.githubusercontent.com/aimindseye/aimindseye/main/aimindseye-banner.svg" alt="aimindseye. Embedded Rust, e-ink and mobile development" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aimindseye/rustmix-wave"><img src="https://img.shields.io/badge/Flagship-Rustmix-F97316?style=for-the-badge&logo=rust&logoColor=white" alt="Rustmix"></a>
  <a href="https://github.com/aimindseye/tenseven-launcher"><img src="https://img.shields.io/badge/Android-TenSeven-167C80?style=for-the-badge&logo=android&logoColor=white" alt="TenSeven"></a>
  <a href="https://github.com/vaachak-platform"><img src="https://img.shields.io/badge/Org-vaachak--platform-B45309?style=for-the-badge&logo=github&logoColor=white" alt="vaachak-platform"></a>
  <a href="https://github.com/sableos-project"><img src="https://img.shields.io/badge/Org-sableos--project-15803D?style=for-the-badge&logo=github&logoColor=white" alt="sableos-project"></a>
  <a href="https://github.com/piyushdaiya"><img src="https://img.shields.io/badge/Day%20job-piyushdaiya-0B1B33?style=for-the-badge&logo=github&logoColor=white" alt="piyushdaiya"></a>
</p>

<p align="center">
  <a href="https://vaachak.org"><img src="https://img.shields.io/badge/Web-vaachak.org-B45309?style=flat-square" alt="vaachak.org"></a>
  <a href="https://sableos.org"><img src="https://img.shields.io/badge/Web-sableos.org-15803D?style=flat-square" alt="sableos.org"></a>
  <a href="https://aiconsultus.net"><img src="https://img.shields.io/badge/Web-aiconsultus.net-0A55B3?style=flat-square" alt="aiconsultus.net"></a>
</p>

# Hi, I'm Piyush 👋

This is my **maker and research account**. I build open firmware for e-ink and embedded devices (Rust on ESP32, plus a kid-safe study firmware), Android apps and OS research for keyboard-first phones, and documentation for devices that don't come with any.

By day I'm an AI strategy and financial-crime consultant. Find that work at [**aiconsultus.net**](https://aiconsultus.net), [**piyushdaiya**](https://github.com/piyushdaiya) and [LinkedIn](https://www.linkedin.com/in/piyush-daiya/).

---

## 🦀 Flagship: Rustmix, open Rust firmware for e-paper devices

Rustmix is a family of Rust firmware and companion apps for e-ink readers and ESP32 boards. I treat the devices as products: reading, notes, calendar, dictionaries, games and remote control, not just a display demo.

| Project | Target hardware | What it is |
|---|---|---|
| [**rustmix-wave**](https://github.com/aimindseye/rustmix-wave) | Waveshare ESP32-S3 3.97" e-paper (SSD1677, 800×480) | Modular Rust and ESP-IDF firmware with a rotary-first shell: TXT/EPUB reader with TOC, bookmarks and per-book resume; voice notes with WAV recording and playback; native dictionary; calendar; RTC alarms; weather; Wi-Fi file-transfer portal; sensor-driven Lua games |
| [**rustmix-x4-firmware**](https://github.com/aimindseye/rustmix-x4-firmware) | Xteink X4 (ESP32-C3, SSD1677, 800×480) | A neutral open reader firmware with first-boot SD provisioning, Lua apps, custom fonts, dictionary shards, flashcards and sleep images. Includes properly shaped **Hindi, Sanskrit and Gujarati** EPUB rendering via host-prepared caches |
| [**rustmix-watch-remote**](https://github.com/aimindseye/rustmix-watch-remote) | Samsung Wear OS watch | A watch app that turns pages on Rustmix devices over a custom BLE GATT protocol (RRBP), validated end to end on TXT and EPUB readers |
| [**ESP32-S3-Touch-LCD-1.85C-Assistant**](https://github.com/aimindseye/ESP32-S3-Touch-LCD-1.85C-Assistant) | Waveshare ESP32-S3 1.85" round touch LCD | A compact round-screen assistant in Rust with home, weather, SD music, internet radio and settings pages; v1.1.0 stabilised radio playback with a PSRAM-backed stream buffer |

### Also in firmware: HelloStickyOS

| Project | Target hardware | What it is |
|---|---|---|
| [**hellostickyos**](https://github.com/aimindseye/hellostickyos) | Seeed Studio reTerminal Sticky | A reading, study and play firmware designed for a sixth grader, with no open web browser or social feed. Six places from Home: **Read** (DRM-free EPUB, TXT and Markdown with library, progress and bookmarks), **Study** (spaced-repetition flashcards), **Tutor** (short lessons with spiral review), **Voice Studio** (WAV recording to SD), **PET Room** (a reading companion with earned Star Coins) and a curated **Games Shelf**. Parents set a PIN, daily study goals and quiet hours. **v1.0.0 released**, MIT licensed |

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

## 📱 Mobile: keyboard-first Android phones

I build for BlackBerry-style phones with a physical keyboard, such as the Unihertz Titan 2 and the Zinwa Q25 and Q27. The work has three layers: OS research, a family of standalone apps that run on stock Android, and a health-data ecosystem.

### OS and device research (SableOS)

| Repo | What it is |
|---|---|
| [**sableos**](https://github.com/aimindseye/sableos) | Integration and build authority for SableOS, an experimental privacy- and security-focused Android-compatible OS with one product core across touch-first and keyboard-first profiles. The Pixel 7 is the frozen touch-first reference. Public reusable parts live in the [sableos-project](https://github.com/sableos-project) org. Project site: [sableos.org](https://sableos.org) |
| [**unihertz-titan2**](https://github.com/aimindseye/unihertz-titan2) | Titan 2 device research: factory baseline, firmware lineage equivalence across OTA releases, bootloader and AVB analysis, Treble and GSI feasibility, camera topology (including a hidden rear telephoto), and physical-keyboard app research |

**Where it stands (2026-11-03):** Titan 2 and Titan 2 Elite ROM and GSI development is **closed until further notice**. Active device priorities are the **Zinwa Q25 and Q27**. Bring-up evidence, including a failed first-boot attempt, is documented rather than hidden. Raw firmware, dumps and device identifiers are kept out of public repos.

### TenSeven: apps for keyboard phones, on stock Android

A family of apps ported from SableOS so they install on ordinary Android 14+ phones with no root and no custom ROM. All are Apache-2.0, signed release builds, with CI covering unit tests, lint, detekt, ktlint, CodeQL, Gitleaks, MobSF and SonarCloud.

| App | What it does | Status |
|---|---|---|
| [**tenseven-launcher**](https://github.com/aimindseye/tenseven-launcher) | Keyboard-first home screen with BlackBerry 7 and BlackBerry 10 style layouts, type-to-search command bar, notification Hub, Active Frames and widgets. No Internet permission | **v1.0.0 released**, tested on Titan 2; a modular 2.0 is designed but not released |
| [**tenseven-keyboard**](https://github.com/aimindseye/tenseven-keyboard) | Input method that types from the physical keys: word bar (English plus Spanish, French, German), emoji search, stealth in password and private fields, experimental touchpad gestures. No Internet permission | CI-qualified, device testing pending |
| [**tenseven-spaces**](https://github.com/aimindseye/tenseven-spaces) | A separate Work space on your phone with no company device manager, built on Android work profiles, with per-app controls and a separate work lock. No permissions; 18 translations | CI-qualified, device testing pending |
| [**tenseven-terminal**](https://github.com/aimindseye/tenseven-terminal) | SSH terminal forked from ConnectBot, with a keyboard integration contract, bundled Nerd Font, colour themes, opt-in command history and a Zsh setup helper | CI-qualified, device testing pending |
| [**tenseven-cosgrove**](https://github.com/aimindseye/tenseven-cosgrove) | A discreet assistant that answers from your own model (Ollama, LM Studio, llama.cpp) or a hosted provider under your own key, with on-device speech, contact and calendar answers that need no model, and no account or analytics | CI-qualified, device testing pending |

### Sable apps

| App | What it is | Status |
|---|---|---|
| [**sablegames**](https://github.com/aimindseye/sablegames) | Twenty keyboard-first games, each its own app: a sandboxed Lua game console, Indian card games, Ludo, Snakes & Ladders, a downhill bike roguelite, a first-person arena roguelite and a neon highway runner. No Internet permission | **v2.2.0 released** |
| [**sable-reader**](https://github.com/aimindseye/sable-reader) | Offline reader for EPUB, PDF, comics (CBZ and CBR) and M4B audiobooks, with per-device profiles and local profiles with PINs | Tested on Zinwa Q25; first release not yet published |
| [**sable-watch**](https://github.com/aimindseye/sable-watch) | A BlackBerry 10 style Wear OS watch face with complications, a World Clock source and a phone companion, built in Watch Face Format | Watch face and World Clock working; phone app in progress |

### Sable Health: a privacy-first health-data ecosystem

Combines health data from wearables on a keyboard-first phone, with no accounts, telemetry or remote service. Not a medical device.

```mermaid
flowchart LR
    G["Google Health / Fitbit Air<br/>sleep data"] --> B["sablehealth-bridge<br/>sleep-only sync"]
    B -- "writes records" --> HC["Android Health Connect"]
    HC -- "read-only" --> H["sablehealth<br/>keyboard-first viewer"]
```

| Repo | What it is |
|---|---|
| [**sablehealth**](https://github.com/aimindseye/sablehealth) | Keyboard-first wellness viewer for the Zinwa Q25, Unihertz Titan 2, Zinwa P26 and other Android phones: configurable dashboard, sleep, move and vitals views, three hardware profiles and local-only data. Reads from Health Connect only |
| [**sablehealth-bridge**](https://github.com/aimindseye/sablehealth-bridge) | Native Android bridge that reads Google Health sleep data and writes it to Health Connect, with manual review, optional insert-only automatic sync, a durable journal and no tokens stored. Personal-use qualification; not approved for public distribution |

---

## 📚 Device research and documentation

| Project | What it is |
|---|---|
| [**rokid-ai-glasses**](https://github.com/aimindseye/rokid-ai-glasses) | An independent, unofficial community wiki for the display-free Rokid AI Glasses Style, with consumer, developer and research tracks. It publishes sanitized, labelled evidence from numbered test programs and states what has *not* been proven. Not affiliated with Rokid |
| [**hisense-a9**](https://github.com/aimindseye/hisense-a9) | My most-starred repo: a practical guide for modifying the Hisense A9 e-ink phone, covering non-root tweaks, bootloader unlock, rooting, GSI and LineageOS, backup and restore, and stock-ROM recovery |

## 🏢 Organizations I run

- **[Vaachak Platform](https://github.com/vaachak-platform)** ([vaachak.org](https://vaachak.org)): an open-source, privacy-first reading ecosystem for e-ink and modern devices. Offline-first Android EPUB reader, encrypted zero-knowledge sync backend, a shared-core Rust OS for ESP32 e-paper devices, and Indian-language reading and TTS support.
- **[SableOS Project](https://github.com/sableos-project)** ([sableos.org](https://sableos.org)): the public home for SableOS architecture, source and build work. Active device priorities are the Zinwa Q25 and Q27, with the Pixel 7 as a frozen touch-first reference.

## ⚙️ Stack

<p>
  <img src="https://skillicons.dev/icons?i=rust,c,kotlin,java,py,bash,linux,androidstudio,gradle,githubactions&perline=10" alt="Rust, C, Kotlin, Java, Python, Bash, Linux, Android Studio, Gradle, GitHub Actions">
</p>

**Firmware:** Rust (`no_std` and ESP-IDF) · ESP32-S3 · ESP32-C3 · SSD1677 e-paper · I2S audio · RTC, IMU and PMIC drivers · BLE GATT · Lua scripting
**Android:** Kotlin · Jetpack Compose · WorkManager · Health Connect · Google Health API · Wear OS Watch Face Format · IME and launcher development · work profiles
**OS research:** AOSP and Treble GSIs · AVB and bootloader analysis · MediaTek firmware lineage · fastboot and EDL workflows
**Quality and security:** Gradle lockfiles and dependency verification · detekt · ktlint · Kover · CodeQL · Gitleaks · MobSF · SonarCloud · Dependabot · signed release scripts with checksums

## 🧭 How I build

- **Reference-quality docs.** User guide, architecture, board contract, smoke-test, release and known-issues files alongside the code.
- **Say what's proven.** Each README separates what has been validated on hardware from what is planned. Apps that pass CI but haven't yet run on a device say so.
- **Privacy by default.** Many apps request no Internet permission, there are no accounts or analytics, and health and device data stays on the phone.
- **Open and respectful.** Unofficial projects are labelled as such. Raw logs, keys, device identifiers and proprietary firmware stay out of public repos.
- **Real devices.** Everything here targets hardware I own, not just simulators.

## 🎯 Hardware I build for or with

Waveshare ESP32-S3 3.97" e-paper · Xteink X4 · Seeed Studio reTerminal Sticky · Waveshare ESP32-S3 1.85" round touch LCD · Samsung Wear OS watches · Rokid AI Glasses Style · Hisense A9 · Boox and Kobo e-readers · Unihertz Titan 2 and Titan 2 Elite · Zinwa Q25, Q27 and P26 · Pixel 7

## 🤝 Connect

Open an issue or discussion on any repo, or find me on [LinkedIn](https://www.linkedin.com/in/piyush-daiya/). Professional and consulting work lives at [**aiconsultus.net**](https://aiconsultus.net) and [**piyushdaiya**](https://github.com/piyushdaiya).

<sub>Custom firmware and OS images can brick devices. Everything here is provided as-is for learning and personal use. Sable Health is not a medical device. I'm not affiliated with Waveshare, Xteink, Rokid, Hisense, Samsung, Google, Fitbit, BlackBerry, Unihertz, Zinwa or any other vendor named above.</sub>
