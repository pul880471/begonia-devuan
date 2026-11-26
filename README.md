<div align="center">

# 📱 Begonia GNU/Linux

**Native Devuan 5 (ARM64) Desktop on Xiaomi Redmi Note 8 Pro (MT6785 / Helio G90T)**

`Zero Halium` · `Zero libhybris` · `Zero Android LXC` · `Zero systemd` · `Zero Writes to Android UFS`

![Device](https://img.shields.io/badge/Device-Redmi%20Note%208%20Pro%20(begonia)-blue?style=flat-square)
![SoC](https://img.shields.io/badge/SoC-MediaTek%20MT6785%20%2F%20Helio%20G90T-orange?style=flat-square)
![OS](https://img.shields.io/badge/OS-Devuan%205%20(ARM64)-purple?style=flat-square)
![Kernel](https://img.shields.io/badge/Kernel-4.14.356--openela--rc1-green?style=flat-square)
![Init](https://img.shields.io/badge/Init-OpenRC-red?style=flat-square)
![Releases](https://img.shields.io/badge/Releases-Docs%20Only-lightgrey?style=flat-square)

[Overview](#-overview) •
[Why No Halium?](#%EF%B8%8F-why-no-halium) •
[Feature Matrix](#%EF%B8%8F-hardware--feature-matrix) •
[Architecture](#%EF%B8%8F-system-architecture) •
[Technical Rundown](#-technical-rundown) •
[Screenshots](#-screenshots) •
[Disclaimer](#%EF%B8%8F-disclaimer)

</div>

---

> [!IMPORTANT]
> **Documentation & Research Showcase Only** — There are no GitHub Releases, no rootfs images, no kernel zips, and no downloadable vendor blobs in this repository. Everything here documents a personal hardware bring-up experiment running directly on real hardware.

## ✨ Overview

**Begonia GNU/Linux** is a standalone, native **Devuan GNU/Linux 5 (Daedalus / Debian 12 ARM64)** desktop environment booted from an external microSD card on a **Xiaomi Redmi Note 8 Pro (`begonia`)** via a RAM-only 2nd-stage U-Boot (`fastboot boot`).

Instead of wrapping Android inside an LXC container, this setup runs a clean `glibc 2.36` + `OpenRC` Linux userspace with **KDE Plasma 5.27 (native 2340×1080)**, internal Wi-Fi, BlueZ 5.2 Bluetooth TWS audio, Hi-Res 32-bit/96 kHz USB-C DAC + SmartPA speaker/3.5mm auto-switching, and live 4G LTE cellular data over MediaTek's hardware DPMAIF (`ccmni`) DMA engine — without touching or flashing a single byte on Android's internal UFS storage.

### Highlights
* 🚀 **Non-Destructive Dual Boot** — Boots RAM-only via `fastboot boot` onto a 2-partition microSD (`FAT32` boot + `ext4` rootfs). Internal Android UFS stays 100% untouched and kernel-locked read-only (`blockdev --setro`).
* 📡 **Real Native 4G LTE Data (`ccmni*`)** — Full MediaTek MT6785 CCCI MD1 (`MOLY.LR13`) bring-up without `rild`, `ofono`, or `servicemanager`, complete with a custom Breeze Dark GTK3 manager GUI (`begonia-4g-gui`).
* 🎧 **Native BlueZ 5.66 Bluetooth 5.2 + A2DP** — Custom `/dev/stpbt` ↔ `/dev/vhci` userspace HCI bridge streaming live A2DP audio to TWS earbuds via KDE `bluedevil` & PulseAudio.
* 🔊 **4-Way Audio Pipeline** — NXP TFA9874 SmartPA speaker, automatic exclusive 3.5mm headphone jack-sense switching, live hotplug 32-bit/96 kHz USB-C DAC auto-routing, and optional 96 kHz TCP PC audio bridge.
* 🖥️ **Native 1080p KDE Plasma 5.27** — Custom C framebuffer compositor (`begonia-fbdisplay`) with L1-cache-friendly 32×32 dirty-tile 90° CCW rotation at 50 FPS + live hotplug USB OTG mouse & keyboard.

---

## 🧩 Device & Stack

| Layer | Specification |
| :--- | :--- |
| **Hardware** | Xiaomi Redmi Note 8 Pro (`begonia`) — MT6785 (2× A76 + 6× A55), 6 GB RAM, UFS 2.1 + microSD |
| **Boot Flow** | Stock MediaTek LK → RAM-only 2nd-stage U-Boot → microSD P1 (`vfat`) → P2 (`ext4`) |
| **Kernel** | Custom downstream `4.14.356-openela-rc1` (BlueZ/VHCI + `close_range()` fix + SD `slot-gpio` fix) |
| **OS & Init** | Devuan GNU/Linux 5 Daedalus (`arm64`), `glibc 2.36`, `OpenRC` (strictly no `systemd`) |
| **Desktop** | KDE Plasma 5.27 (Breeze Dark, native 2340×1080), Firefox ESR, Onboard virtual keyboard |
| **Vendor Bridges** | Minimal standalone Bionic daemons (`wmt_*`, `ccci_*`) + tiny ~5–6 KB `-nostdlib` C shims |

---

## ⚔️ Why No Halium?

| Aspect | Halium (Droidian / Ubuntu Touch) | This Native Devuan Build |
| :--- | :--- | :--- |
| **Runtime Architecture** | Full Android system/vendor LXC container (`init`, Binder, `servicemanager`, HALs) + `libhybris` | **100% Native `glibc` + `OpenRC`** — zero LXC, zero Binder, zero `servicemanager` |
| **Connectivity Stack** | Android HALs + `ofono` / full `rild` | Minimal vendor daemons (`wmt_*`, `ccci_*`) + custom 6 KB `LD_PRELOAD` shims feeding standard Linux (`NetworkManager`, `BlueZ`, `ccmni*`) |
| **Storage Safety** | Typically modifies internal partitions / relies on Android data | **100% external microSD**, zero UFS writes (`blockdev --setro` enforced) |
| **3D GPU Acceleration** | Hardware OpenGL ES via `libhybris` (`gralloc`/`hwcomposer`) | CPU software rendering on `/dev/fb0` (trade-off for staying Halium-free on 4.14) |

---

## 🛠️ Hardware & Feature Matrix

### ✅ Working & Verified on Real Hardware

| Category | Feature | Status | Details |
| :--- | :--- | :---: | :--- |
| **Display** | Native 2340×1080 LCD | ✅ Working | KDE Plasma 5.27 via `Xvfb` + custom C `begonia-fbdisplay` (32×32 dirty-tile 90° CCW rotation @ 50 FPS) |
| **Display** | Hardware Backlight | ✅ Working | `/sys/class/leds/lcd-backlight/brightness` (0–2047), CLI (`bright`) + dark GTK3 touch slider (`begonia-brightness`) |
| **Input** | Capacitive Touchscreen | ✅ Working | Full coordinate rotation mapping + Onboard dark virtual keyboard with 1-tap taskbar toggle |
| **Input** | USB OTG Mouse & Keyboard | ✅ Working | Live hotplug `/sys/class/input/event*` scanner in `begonia-fbdisplay` (desktop arrow cursor, scroll wheel, `evdev+8`) |
| **Power** | Real Battery & Charging | ✅ Working | `begonia-fuelgauge` OCV-compensated 0–100% daemon → `UI_SOC` → `upowerd` → native KDE Battery widget |
| **Audio** | Internal Speaker | ✅ Working | NXP TFA9874 SmartPA firmware (`tfa98xx.cnt`) + ALSA I2S3 / `Ext_Speaker_Amp` (`hw:0,0`) |
| **Audio** | 3.5mm Headphone Jack | ✅ Working | Automatic exclusive Speaker ↔ 3.5mm switching via ACCDET (`EV_SW`) + PulseAudio sink suspend/resume |
| **Audio** | USB-C External DAC | ✅ Working | Live hotplug UAC2 auto-detection, hardware mixer unmute & auto-routing at 32-bit / 96 kHz (verified w/ JadeAudio JA11) |
| **Wireless** | Internal Wi-Fi (`wlan0`) | ✅ Working | MT6785 Connsys (`wmt_loader` + `wmt_launcher` + 64-bit shim) → `/dev/wmtWifi` → NetworkManager |
| **Wireless** | Bluetooth 5.2 (`hci0`) | ✅ Working | Native BlueZ 5.66 + KDE `bluedevil` + A2DP audio via `/dev/stpbt` ↔ `/dev/vhci` bridge (verified w/ TWS earbuds) |
| **Cellular** | 4G LTE Data (`ccmni*`) | ✅ Working | MT6785 CCCI MD1 (`MOLY.LR13`) + 32-bit shim + `/dev/ttyC0` AT + DPMAIF DMA + CLI (`begonia-4g`) & GTK3 GUI (`begonia-4g-gui`) |
| **USB** | USB Networking (`rndis0`) | ✅ Working | USB RNDIS gadget for SSH & development with clean route priority (`wlan0` > `ccmni*` > `rndis0`) |

### 🚧 Not Yet Implemented / Known Limitations

| Category | Feature | Status | Notes |
| :--- | :--- | :---: | :--- |
| **Graphics** | Mali-G76 3D Acceleration | ❌ Not Implemented | Requires `libhybris` + Android `gralloc`/`hwcomposer` (4.14) or mainline Linux + Panfrost |
| **Cellular** | SMS / USSD | ⚠️ Raw AT Only | Works directly on `/dev/ttyC0`; no dedicated GUI app yet |
| **Cellular** | Voice Calls / VoLTE | ❌ Not Implemented | Data plane (`ccmni*`) & AT control work; voice audio routing not wired |
| **Sensors** | Cameras / GPS / NFC / Fingerprint | ❌ Not Tested | Not yet initialized in Linux userspace |
| **Power** | Suspend-to-RAM (Deep Sleep) | ❌ Not Tuned | Currently runs awake desktop profile |

---

## 🏗️ System Architecture

```text
[ Stock MediaTek LK ]
        │ (fastboot boot — RAM-only)
        ▼
[ 2nd-Stage U-Boot ] ──► microSD P1 (FAT32: Image.gz + DTB)
        │
        ▼
[ Linux 4.14.356-openela-rc1 ] ──► Internal UFS locked RO (blockdev --setro)
        │
        ▼
[ Devuan 5 ARM64 (glibc 2.36 + OpenRC) on microSD P2 (ext4) ]
   ├── Display/Input : Xvfb + begonia-fbdisplay (/dev/fb0) + OTG evdev
   ├── Audio (4-Way) : PulseAudio / ALSA ──► SmartPA | 3.5mm | USB-C DAC | TCP
   ├── Wireless      : wmt_* + 64-bit shim ──► wlan0 (NM) & /dev/stpbt ↔ vhci (BlueZ)
   └── Cellular 4G   : ccci_* + 32-bit shim ──► /dev/ttyC0 + DPMAIF (ccmni*)
