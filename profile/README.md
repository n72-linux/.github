# n72-linux

Linux `7.3.6`, U-Boot, PowerVR MBX Lite 3D drivers, Alpine Linux `v3.24` (`armhf`) userspace, touch launcher, RetroArch, native ARMv6 `touchHLE`, and untethered dual-boot tooling for the **Apple iPod touch (2nd generation)** (`N72AP`, Samsung `S5L8720`, ARM1176JZF-S, 128 MiB SDRAM).

> **Zero Proprietary Blobs Policy:** None of the `n72-linux` repositories distribute Apple or Broadcom firmware, private keys, or non-commercial emulator cores. [`n72-install`](https://github.com/n72-linux/n72-linux/tree/main/installer) extracts the required firmware directly from your own jailbroken iPod touch 2G before assembling bootable images locally.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/home.png" width="180" alt="Home screen with clock widget, app grid, and dock" /><br /><sub><b>Home &amp; iOS/Linux Apps</b></sub></td>
    <td align="center"><img src="screenshots/shade.png" width="180" alt="Quick settings shade with Wi-Fi, Bluetooth, Night Shift, and brightness controls" /><br /><sub><b>Quick Settings Shade</b></sub></td>
    <td align="center"><img src="screenshots/games.png" width="180" alt="Games launcher showing RetroArch titles" /><br /><sub><b>Games Launcher</b></sub></td>
    <td align="center"><img src="screenshots/about.png" width="180" alt="About page showing S5L8720, Linux 7.3.6, memory, and battery" /><br /><sub><b>Device &amp; System Info</b></sub></td>
  </tr>
</table>

## Start Here

- **[Latest Release (`v1.0.0`)](https://github.com/n72-linux/n72-linux/releases/tag/v1.0.0)** — Verified firmware-free kernel, DTB, U-Boot, initramfs, OS picker, and Alpine rootfs release assets
- **[Installation Guide (`n72-install`)](https://github.com/n72-linux/n72-linux/blob/main/docs/guide/installation.md)** — Step-by-step untethered dual-boot setup alongside iOS 4.2.1
- **[First-Boot & Usage Guide](https://github.com/n72-linux/n72-linux/blob/main/docs/guide/getting-started.md)** — Wi-Fi, USB Net (`192.168.7.2`) & MTP, media, RetroArch, and `touchHLE`
- **[Packages & Updates (`apk`)](https://github.com/n72-linux/n72-linux/blob/main/docs/guide/packages-and-updates.md)** — Modular Alpine packages served from `https://n72-linux.github.io/packages/v3.24`
- **[Untethered OS Picker](https://github.com/n72-linux/n72-linux/blob/main/docs/guide/os-picker.md)** & **[Rescue Initramfs & DFU Recovery](https://github.com/n72-linux/n72-linux/blob/main/docs/guide/recovery.md)**

## Highlights

- **Untethered Dual-Boot:** Cold-boot OS picker (`iOS 4.2.1` or `Alpine Linux`) with `Vol -` instant stock-iOS fallback and iOS **Settings → OS Picker** integration.
- **Display, Touch & 3D:** MIPI DSI panel + 3-layer CLCD KMS (`n72-clcd`), Zephyr2 multitouch (`zephyr2`), and OpenGL ES 1.1 / EGL 1.4 / GBM (`apple-mbx` + `n72-gles`).
- **Audio & Hardware Video:** CS42L58 codec + speaker amp, hardware MP3/AAC/ALAC (`s5l8720-amc`), and H.264 / MPEG-4 decode + V4L2 scaler (`n72-player`).
- **Wireless, Storage & Power:** Broadcom `BCM4325` Wi-Fi + Bluetooth A2DP (`bluez-alsa`), D1759 PMU (`s2idle` / `deep`), image-backed ext4 inside `/private/var/linux.img` (`n72-yaftl`), and switchable USB CDC Ethernet (`192.168.7.2`) / MTP.
- **Userspace:** LVGL 9 touch launcher (`n72-ui`), NetSurf touch browser (`n72-browser`), RetroArch (`n72-retro`), and native ARMv6 iPhone OS app compatibility (`touchHLE`).

## Repositories

| Repository | Description |
|---|---|
| [`n72-linux`](https://github.com/n72-linux/n72-linux) | Consolidated documentation, architecture & hardware guides, and `n72-install` host tool |
| [`linux`](https://github.com/n72-linux/linux) | Linux `7.3.6` kernel for `S5L8720` / `N72AP` (forked from `freemyipod/linux`) |
| [`u-boot`](https://github.com/n72-linux/u-boot) | U-Boot bootloader (`apple_n72_defconfig`, forked from `freemyipod/u-boot`) |
| [`n72-uboot-loader`](https://github.com/n72-linux/n72-uboot-loader) | Untethered iOS 4.2.1 `kern_sploit` hook, framebuffer OS Picker, and Settings bundle |
| [`n72-alpine`](https://github.com/n72-linux/n72-alpine) | Alpine `v3.24` (`armhf`, ARMv6 VFPv2) rootfs, rescue initramfs, device tools, and APK packaging |
| [`n72-gles`](https://github.com/n72-linux/n72-gles) | OpenGL ES 1.1 + EGL 1.4 + GBM driver for PowerVR MBX Lite |
| [`n72-ui`](https://github.com/n72-linux/n72-ui) | Touch home launcher, app switcher, settings, media/files UI (LVGL 9) |
| [`n72-browser`](https://github.com/n72-linux/n72-browser) | Touch web browser frontend over NetSurf 3.11 |
| [`n72-retro`](https://github.com/n72-linux/n72-retro) | RetroArch + libretro cores tuned for ARM1176 |
| [`n72-string`](https://github.com/n72-linux/n72-string) | ARM1176 assembly `memset` / `memcmp` drop-in |
| [`touchHLE`](https://github.com/n72-linux/touchHLE) | Native ARMv6 backend for running legacy iPhone OS apps (forked from `touchHLE/touchHLE`) |
| [`packages`](https://github.com/n72-linux/packages) | Signed public Alpine `armhf` APK package repository (`n72-linux.github.io/packages`) |
