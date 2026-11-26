Native Devuan GNU/Linux on Redmi Note 8 Pro (begonia / MT6785)

Status: Personal Research & Hardware Bring-Up Showcase
Notice: This repository is documentation only — no prebuilt rootfs images, no GitHub Releases, no download links, and no proprietary vendor blobs/firmware are distributed here.

A standalone, pure native Devuan GNU/Linux 5 (Daedalus / Debian 12 ARM64) desktop running directly on a Xiaomi Redmi Note 8 Pro (begonia / MediaTek Helio G90T MT6785) from an external microSD card — with zero Android container, zero Halium, zero libhybris, zero systemd, and zero writes to internal Android UFS storage.

Overview & Design Goals

Unlike Halium-based ports (Droidian / Ubuntu Touch) that run an Android system/vendor LXC container with libhybris and systemd, this bring-up runs native glibc 2.36 + OpenRC directly on top of a lightly patched downstream 4.14.356 Begonia kernel:

100% Non-Destructive Dual Boot: Booted RAM-only via 2nd-stage U-Boot (fastboot boot), never flashing any Android partition. Internal UFS storage remains untouched and is kernel-locked read-only (blockdev --setro) whenever modem daemons run.
Zero Halium / Zero Binder / Zero servicemanager: Proprietary MediaTek subsystems (Connsys Wi-Fi/BT and CCCI 4G LTE baseband) are initialized using minimal standalone Bionic daemons wrapped with tiny (~5–6 KB) -nostdlib C LD_PRELOAD shims (libfakeprop.so / libfakeprop32.so).
Full Daily-Usable Hardware Stack: Native 1080p KDE Plasma 5.27 desktop, touchscreen + hotplug USB OTG mouse/keyboard, backlight control, real fuel-gauge battery reporting, multi-path audio (SmartPA speaker, 3.5mm auto-switch, Hi-Res USB-C DAC), internal Wi-Fi, Bluetooth 5.2 TWS audio, and native 4G LTE mobile data over hardware DMA (DPMAIF/ccmni).
Hardware & Software Specs
Component	Details
Device	Xiaomi Redmi Note 8 Pro (begonia)
SoC	MediaTek Helio G90T (MT6785, 2x Cortex-A76 + 6x Cortex-A55)
Kernel	Custom downstream 4.14.356-openela-rc1 (ARM64, CONFIG_BT + VHCI + Linux fixes)
Boot Chain	Stock LK → RAM-only 2nd-stage U-Boot (fastboot boot) → microSD P1 (FAT32) → P2 (ext4)
OS / Init	Devuan GNU/Linux 5 Daedalus (ARM64, glibc 2.36, OpenRC, no systemd)
Desktop	KDE Plasma 5.27 (native 2340x1080 landscape, Breeze Dark, Firefox ESR, Onboard)
Feature Matrix
Working & Verified Live
Subsystem	Status	Implementation Highlights
Display (2340x1080)	✅ Working	Xvfb + custom C framebuffer compositor (begonia-fbdisplay) pushing L1-cache-friendly 32x32 dirty-tile 90° CCW rotation to /dev/fb0 at 50 FPS
Touchscreen & USB OTG Input	✅ Working	Capacitive touch + automatic hotplug USB OTG mouse (with desktop cursor & scroll wheel) and keyboard (evdev+8), plus dark Onboard virtual keyboard
LCD Backlight	✅ Working	Hardware /sys/class/leds/lcd-backlight/brightness (0–2047) with CLI (bright) + touch-friendly Breeze Dark GTK3 slider GUI (begonia-brightness)
Battery / Fuel Gauge	✅ Working	begonia-fuelgauge daemon computes OCV-compensated 0–100% from hardware voltage_now/current_now → UI_SOC → upowerd → native KDE Plasma battery widget
Internal Speaker	✅ Working	NXP TFA9874 SmartPA firmware (tfa98xx.cnt) + ALSA I2S3 / Ext_Speaker_Amp routing on hw:0,0 (mt6785-mt6359)
3.5mm Headphone Jack	✅ Working	Automatic exclusive Speaker ↔ 3.5mm jack switching via /dev/input/event0 (ACCDET EV_SW) with PulseAudio sink suspend/resume (no audio drop or dual-output bleed)
USB-C External DAC	✅ Working	Live hotplug UAC2 detection (begonia-audio-watcher), hardware mixer unmute, auto-loaded plughw at 32-bit / 96 kHz (s32le@96000Hz, verified with JadeAudio JA11)
Internal Wi-Fi (wlan0)	✅ Working	MediaTek Connsys initialized via wmt_loader + wmt_launcher + 64-bit property shim → /dev/wmtWifi → standard Linux NetworkManager
Bluetooth 5.2 (hci0 + A2DP)	✅ Working	Kernel BlueZ (CONFIG_BT_HCIVHCI=y) + custom /dev/stpbt ↔ /dev/vhci bridge (begonia-bt-bridge) + bluedevil + pulseaudio-module-bluetooth (verified live A2DP streaming to TWS earbuds)
4G LTE Cellular Data (ccmni*)	✅ Working	Native MT6785 CCCI MD1 (MOLY.LR13) baseband bring-up via 32-bit Bionic shim + AT control (/dev/ttyC0) + hardware DMA DPMAIF/ccmni* + CLI (begonia-4g) & Breeze Dark GTK3 GUI (begonia-4g-gui)
USB Networking (rndis0)	✅ Working	USB RNDIS gadget for SSH/remote dev alongside Wi-Fi and 4G LTE with proper route metric priority
Not Yet Implemented / Limitations
Subsystem	Status	Notes
3D GPU Acceleration (Mali-G76)	❌ Not implemented	Uses CPU software rendering on /dev/fb0; downstream 4.14 Mali driver requires Android gralloc/hwcomposer (intentionally avoided to stay Halium-free; open-source Panfrost requires mainline Linux)
Cameras (Mediatek ISP)	❌ Not tested	Proprietary camera HAL / ISP stack not ported
Voice Calls / VoLTE Audio	❌ Not implemented	Cellular data (ccmni*) and AT port work; voice audio routing & dialer not wired
SMS / USSD UI	⚠️ Raw AT only	Accessible directly via /dev/ttyC0, no GUI frontend built yet
GPS / NFC / Fingerprint	❌ Not tested	Not initialized yet
Suspend-to-RAM / Deep Sleep	❌ Not tuned	Runs awake desktop profile
System Architecture
Technical Engineering Rundown

A summary of the key low-level obstacles encountered and how each was solved cleanly in kernel space or userspace.

1. Kernel Patches (4.14.356)
close_range() 25-Second Syscall Stall (fs/file.c)
Problem: Modern glibc 2.36 tools (python3, apt, dbus, Plasma helpers) call close_range(fd, ~0U, ...). On this 4.14 backport, __range_close() iterated up to ~0U instead of clamping to the process's max_fds, causing a ~25-second freeze per process spawn.
Fix: Clamped max_fd to last_fd(files_fdtable(cur_fds)) inside __range_close(). Latency dropped from ~25,000 ms to 0.06 ms.
Native BlueZ & Linux Desktop Kernel Configs
Enabled CONFIG_BT=y, CONFIG_BT_HCIVHCI=y, CONFIG_BT_RFCOMM, CONFIG_BT_BNEP, CONFIG_BT_HIDP, CONFIG_BT_LE, CONFIG_UHID, CONFIG_INPUT_UINPUT, CONFIG_DEVTMPFS, CONFIG_SYSVIPC, CONFIG_IPC_NS, CONFIG_USER_NS, and CONFIG_CGROUP_DEVICE.
Hybrid SIM / microSD Tray Eject Fix (drivers/mmc/core/slot-gpio.c)
Problem: On begonia, the SIM tray hot-plug interrupt shares GPIO 8 with the microSD (msdc1) card-detect pin (cd-gpios). ~200 ms after booting the 4G baseband (MD1), the modem's SIM hot-plug EINT setup triggered mmc_gpio_cd_irqt(), causing the kernel to eject mmc0 (mmc0: card removed) out from under the mounted ext4 rootfs.
Fix: Guarded mmc_gpio_cd_irqt() so that when booted into Linux (rdinit=/init in saved_command_line) and host->card != NULL, spurious cd_irq edges are ignored. Normal Android hot-swap behavior remains 100% untouched.
2. Display, Input, Power & Audio
Framebuffer Compositor (begonia-fbdisplay): Renders a native 2340x1080 Xvfb desktop onto the 1080x2340 portrait hardware /dev/fb0 using 32x32 dirty-tile 90° CCW rotation (minimizing L1 cache misses) while handling capacitive touch and live hotplug USB OTG mouse/keyboard scanning in parallel threads.
Audio Watchdog (begonia-audio-watcher): Initializes the NXP TFA9874 SmartPA (tfa98xx.cnt), listens to /dev/input/event0 (ACCDET jack switch) to suspend/switch/resume begonia_internal cleanly between exclusive Speaker and 3.5mm paths, and monitors /proc/asound/pcm to auto-configure external USB-C UAC2 DACs at 32-bit / 96 kHz with automatic stream migration.
Fuel Gauge (begonia-fuelgauge): Computes OCV-compensated SoC from raw battery voltage/current and feeds /sys/devices/platform/battery/UI_SOC so upowerd and KDE Plasma show accurate live percentage and charging state.
3. Wi-Fi & Bluetooth 5.2 (MediaTek Connsys Without Halium)
Wi-Fi (wlan0): Staged minimal 64-bit Bionic runtime + Connsys firmware and wrote a tiny -nostdlib shim (libfakeprop.so) providing vendor.service.nvram_init=Ready. Running wmt_loader → wmt_launcher → writing 1 to /dev/wmtWifi brings up native wlan0 for NetworkManager.
Bluetooth 5.2 (hci0): Wrote a userspace HCI bridge (begonia-bt-bridge) bridging MediaTek's /dev/stpbt character device to Linux BlueZ's /dev/vhci. Intercepted and synthesized a clean Command Complete (status=0x00) for optional HCI opcode 0x0c77 (Read Synchronization Train Parameters), which the MT6785 BT 5.2 firmware rejects with 0x01 and otherwise caused hciconfig hci0 up to abort. Result: full BlueZ 5.66 + KDE bluedevil + A2DP audio streaming to TWS earbuds.
4. Native 4G LTE Cellular Data (MT6785 CCCI / MD1 / DPMAIF)

Bringing up MediaTek's Gen95 (MOLY.LR13) 4G LTE modem without Android's init, servicemanager, or rild required solving four layered issues:

32-bit ARM Userspace Runtime: ccci_fsd, ccci_rpcd, and ccci_mdinit are 32-bit ARM (ELF32) binaries requiring /system/bin/linker and 32-bit Bionic libraries (CONFIG_COMPAT=y).
32-bit Shim (libfakeprop32.so): Cross-compiled a ~5 KB 32-bit ARM -nostdlib LD_PRELOAD shim providing:
Cross-process shared property store (/tmp/mtk_props) implementing __system_property_{get,set}, property_{get,set}, and mtk_property_{get,set} (including init.svc.vendor.*=running so ccci_mdinit keeps MD1 alive after reaching md1:4 READY).
__android_log_print / __android_log_buf_print redirection to stderr for live debugging.
acquire_wake_lock() / release_wake_lock() no-op stubs: Android 11's libhardware_legacy.so calls AServiceManager_waitForService(ISystemSuspend) over Binder, which otherwise trapped ccci_fsd in a 100% CPU clock_gettime() spinloop during HS2 handshake.
Read-Only UFS Safety: All internal UFS block devices (/dev/sd[abc]*) are kernel-locked read-only (blockdev --setro) before starting CCCI daemons; ccci_fsd serves modem NVRAM/calibration requests exclusively from safe local copies on the microSD card.
MediaTek Gen95 PDN & ccmni DPMAIF Binding (begonia-4g + begonia-4g-gui):
Standard AT+CGDATA does not bind ccmni on MOLY.LR13. Instead, the modem uses MediaTek's Gen95 APN table & PDN flow:
Radio bring-up: AT+EBOOT=1 → AT+EFUN=1 → AT+CFUN=1
Custom APN registration (works across carriers): AT+EAPNLOCK=1 → AT+EAPNSET="<apn>",1,"","" → AT+EAPNSET="<apn>",2,"type=default;protocol=IP;..." → AT+EAPNLOCK=0
PDN activation & DPMAIF interface binding: AT+EDALLOW=1 → AT+ECNCFG=1,,,1 → AT+EAPNACT=1,"<apn>","default",0 → parse +EIF: <trans_id>, ifup, ..., <ipv4> where ccmni<N> maps to trans_id % 100 → confirm AP interface state via AT+EPDN=<aid>,"ifst",1 + AT+EIF=<trans_id>,"ifst","up",1 + AT+EIFCONFIG=1.
Configured the assigned ccmni<N> IPv4 (/32, MTU 1500), carrier DNS from AT+CGCONTRDP, rp_filter=0, and route metrics (wlan0: 600, ccmni*: 700 fallback / 100 primary, rndis0: 900).
Built a Breeze Dark GTK3 GUI (4G Mobile Data) displaying live operator/RAT, signal bar (dBm/CSQ), IPv4/DNS, session RX/TX counters, APN presets, and one-tap route priority switching.
Disclaimer
This repository is an educational & technical documentation project only.
No OS images, no kernel releases, no firmware dumps, and no proprietary Android/MediaTek binaries are hosted or provided here.
Any experiments involving MediaTek modem/NVRAM subsystems must strictly protect internal UFS partitions (e.g., blockdev --setro) to avoid corrupting device IMEI or baseband calibration.
