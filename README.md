# Rog-Zephyrus-M16-GU603ZM-Hackintosh

**ASUS ROG Zephyrus M16 (2022) GU603ZM — Hackintosh EFI**

适用于 ASUS ROG Zephyrus M16（2022，GU603ZM）的黑苹果 EFI 文件夹。

如果这个 EFI 对你有帮助，请给这个项目点个 Star。

---

## 简介

此存储库包含 ROG Zephyrus M16 (2022) GU603ZM Hackintosh 的 EFI 文件夹。

- 此 EFI 文件夹基于 **OpenCore 1.0.9** 和 **macOS Tahoe 26.7.3 (25G342)**。
- 专门为 ROG Zephyrus M16 (2022) GU603ZM 设计，也可用于硬件类似的其他笔记本电脑。
- 此 EFI 文件夹仅用于教育目的。对于使用过程中造成的任何设备损坏，作者概不负责。使用前请先阅读 OpenCore 文档。

### 功能与改动说明

1. **rog-v25-package 驱动包**

   包含三个经过修改的驱动：`AsusWmi.kext`、`IntelPower.kext`、`SMCNvidiaGPU.kext`，以便让 iStat Menus 正常显示数据。

2. **ROGcontrol 控制中心**

   经过修改后适配 12700H，并增加了键盘神光同步、键盘呼吸颜色等功能（原版只有单一颜色，只能调节亮度，无法调节颜色）。它基于 MHelper-0.3.1（<https://github.com/FranciumOS-org/MHelper>）与 RogControl 0.6.0（*ROG Control for macOS on the ASUS ROG Zephyrus G14 (GA403WM)*，原版仅支持 AMD CPU，<https://github.com/thanhnndev/rog-control-macos>）合并修改而成。ROGcontrol 已重新打包，加入中文语言包和内置扬声器与耳机的自动切换界面，并已通过认证。传感器部分使用 WorkBuddy 修改的 `AsusWmi.kext`，电源部分使用 12700H 专用的 `IntelPower.kext` 修改版。

3. **麦克风驱动适配**

   修改了 `IntelSSTDMIC.kext`，使其适配 Alder Lake（第 12 代）平台。

4. **专用声卡 ID（四个扬声器修复）**

   本机使用 ROG Zephyrus M16 (GU603ZM) 专用声卡 ID `layout-id` 为 **93**（`alc-layout-id=0x5d`），已包含在 EFI 的 AppleALC 中。内置四个扬声器（2 个高音 + 2 个低音炮）全部正常工作，插入耳机后声音会自动切换到耳机。

   **为什么是 93 而不是 97**：AppleALC 内预置了 93–97 五个 GU603ZM 专用布局。layout 97 名为 "mirrored shared DAC speaker path"，其内嵌 PathMap 的 `IntSpeaker` 为空、没有四声道 DSP，只能输出 2 声道；layout 93 则带有完整的 `Dsp2To4Splitter × 2 + Dsp4ChOutput` 四声道 DSP。但 93 原本缺少高音功放的 GPIO 使能 verb，只有低音炮出声。因此在 layout 93 的 `ConfigData` 中补入了 layout 97 独有的 5 条 verb（引脚配置 `02171c30` / `02171e21` / `02171f03`，以及 GPIO 使能 `02050010` / `02040020`），四声道 DSP 与高音使能同时生效。**AppleALC 二进制未改动**，只修改了 `AppleALC.kext/Contents/Info.plist` 中 layout 93 的 `ConfigData`。

   注：系统「声音设置」中仍显示内建输出为 2 声道属正常现象——4 路由 AppleALC 软件 DSP 在底层拆分，上层只交付 2 路逻辑立体声。

5. **显卡传感器数据**

   `SMCNvidiaGPU` 为修改版，已升级到 2.5 版本，使 iStat Menus 能够正常读取数据。修改前风扇转速不显示、功耗等数据也不正确，原版应该是为桌面平台设计的。

6. **雷电设备支持**

   添加雷电设备注入属性，让雷电设备正常工作。已在终端中确认，但没有雷电设备可供测试（有待验证）。

7. **键盘与触控板**

   键盘和触控板工作正常。已在 DeviceProperties 中添加触控板设备属性；如果不添加，触控板将无法工作。

8. **键盘快捷键**

   快捷键已实现：F1–F5 与 M1–M4 已验证，F6–F12 尚未验证。

9. **kext 加载顺序**

   请勿更改 kext 的加载顺序，否则可能会出现各种问题。

10. **睿频显示**

    `HWPRequestFix-0.3.0-12700H` 为 12700H 专用，最大睿频显示为 4.7 GHz（P 核）/ 3.5 GHz（E 核），读数正常。

11. **WhateverXe 签名依赖**

    `AMFIAnchor.kext` 与 `AMFIAnchorInjector.kext` 是 WhateverXe 正常工作所必需的数字签名组件。进入系统后请安装 `WhateverXe-Graphics-0.4.5.pkg`，否则 WhateverXe 无法工作。

12. **Windows 下的模式切换**

    在 Windows 系统下切换为混合模式，进入 macOS 后默认使用 Intel 显卡，安装驱动包后显示正常。

13. **睡眠功能**

    睡眠功能尚未完善：混合模式下睡眠正常，但独显模式下无法真正省电，风扇仍然会转。

---

## Introduction (English)

This repository contains the EFI folder for the ROG Zephyrus M16 (2022) GU603ZM Hackintosh.

- This EFI folder is based on **OpenCore 1.0.9** and **macOS Tahoe 26.7.3 (25G342)**.
- It is designed specifically for the ROG Zephyrus M16 (2022) GU603ZM, but should also work on other laptops with similar hardware.
- This EFI folder is for educational purposes only. I am not responsible for any damage to your device. Please read the OpenCore documentation before using it.

### Features and changes

1. **rog-v25-package**

   Includes three modified drivers: `AsusWmi.kext`, `IntelPower.kext`, and `SMCNvidiaGPU.kext`, so that iStat Menus displays data correctly.

2. **ROGcontrol**

   Modified for the 12700H, with added keyboard Aura Sync and breathing-color effects (the original only had a single color with adjustable brightness, but no color control). It is based on a merge of MHelper-0.3.1 (<https://github.com/FranciumOS-org/MHelper>) and RogControl 0.6.0 (*ROG Control for macOS on the ASUS ROG Zephyrus G14 (GA403WM)*, originally AMD-only, <https://github.com/thanhnndev/rog-control-macos>). ROGcontrol has been repackaged with a Chinese language pack and an interface for automatically switching between the built-in speakers and headphones, and has been successfully notarized. Sensors use WorkBuddy's modified `AsusWmi.kext`, and power management uses the 12700H-specific modified `IntelPower.kext`.

3. **Microphone driver**

   Modified `IntelSSTDMIC.kext` for the Alder Lake (12th-generation) platform.

4. **Dedicated audio layout (four-speaker fix)**

   This machine uses the dedicated ROG Zephyrus M16 (GU603ZM) audio layout ID `layout-id` **93** (`alc-layout-id=0x5d`), already included in AppleALC inside the EFI. All four built-in speakers (2 tweeters + 2 dual-force woofers) work correctly, and audio switches to the headphones when plugged in.

   **Why 93 instead of 97**: AppleALC ships with five GU603ZM-specific layouts, 93–97. Layout 97 ("mirrored shared DAC speaker path") has an empty `IntSpeaker` path with no four-channel DSP, so it only outputs 2 channels. Layout 93 carries the full `Dsp2To4Splitter × 2 + Dsp4ChOutput` four-channel DSP, but originally lacked the GPIO enable verbs for the tweeters, so only the woofers produced sound. The fix adds layout 97's five unique verbs to layout 93's `ConfigData` (pin config `02171c30` / `02171e21` / `02171f03`, plus GPIO enable `02050010` / `02040020`), enabling both the four-channel DSP and the tweeters. **The AppleALC binary is untouched** — only the layout 93 `ConfigData` in `AppleALC.kext/Contents/Info.plist` was modified.

   Note: the system Sound settings still reporting 2 output channels is expected — the 4 routes are split by AppleALC's software DSP internally, while the upper layer only receives 2 logical stereo channels.

5. **GPU sensor data**

   `SMCNvidiaGPU` is a modified version upgraded to 2.5 so that iStat Menus can read data correctly. Before the modification, the fan speed was not displayed and power readings were wrong; the original version appears to be designed for desktop machines.

6. **Thunderbolt support**

   Added Thunderbolt device injection properties to make Thunderbolt devices work. Confirmed in the terminal, but untested with an actual Thunderbolt device (to be verified).

7. **Keyboard and trackpad**

   The keyboard and trackpad work correctly, with trackpad device properties added to DeviceProperties — without them, the trackpad would not work.

8. **Keyboard shortcuts**

   Shortcuts are implemented: F1–F5 and M1–M4 are verified; F6–F12 are not yet verified.

9. **Kext load order**

   Do not change the kext load order, or you may run into various issues.

10. **Turbo frequency display**

    `HWPRequestFix-0.3.0-12700H` is specific to the 12700H; the maximum turbo frequency is displayed correctly as 4.7 GHz (P-cores) / 3.5 GHz (E-cores).

11. **WhateverXe signature dependency**

    `AMFIAnchor.kext` and `AMFIAnchorInjector.kext` provide the code signature required for WhateverXe to work. After booting into the system, install `WhateverXe-Graphics-0.4.5.pkg`, otherwise WhateverXe will not work.

12. **Mode switching in Windows**

    Switch to hybrid mode in Windows; macOS then boots with Intel graphics, and the display works correctly after installing the driver package.

13. **Sleep**

    Sleep is not fully working: it behaves correctly in hybrid mode, but in dGPU mode the machine does not really save power and the fans keep spinning.

---

## OpenCore version

| Item | Version |
| --- | --- |
| OpenCore | 1.0.9 |
| macOS | Tahoe 26.7.3 (25G342) |

## 修改版第一版 / Modified build v1

2026-12-02 发布的修改版，主要修复内置扬声器只有低音炮出声（高音不工作）的问题。完整 EFI 打包在 [Releases](../../releases) 页面的 `EFI-GU603ZM-mod-v1.zip`。

**改动内容**

| 文件 | 改动 |
| --- | --- |
| `EFI/OC/config.plist` | `DeviceProperties → PciRoot(0x0)/Pci(0x1F,0x3)` 的 `layout-id`：97 → **93** |
| `EFI/OC/Kexts/AppleALC.kext/Contents/Info.plist` | `HDAConfigDefault` 中 CodecID `283902597` / LayoutID `93` 条目的 `ConfigData`，补入 5 条 verb |
| 其他文件 | 未改动；AppleALC 二进制与其他所有 kext 均为原版 |

**补入的 5 条 verb（追加/替换到 layout 93 的 ConfigData）**

```
02171c30   引脚配置：nid 0x21
02171e21   引脚配置：nid 0x21
02171f03   引脚配置：nid 0x21
02050010   GPIO 使能：打开高音功放
02040020   GPIO 使能：打开高音功放
```

**技术背景**

GU603ZM 的 AppleALC 内嵌了 93–97 五个专用布局。layout 97 虽有高音 GPIO 使能，但其 `IntSpeaker` 路径为空，只有 2 声道；layout 93 有完整的四声道 DSP，但缺高音使能。本修改版将两者合并到 93：保留 93 的 `Dsp2To4Splitter × 2 + Dsp4ChOutput` DSP，补入 97 的高音 verb。系统仍显示 2 声道是正常的，4 路是软件 DSP 底层拆分的结果。

**安装方法**

1. 下载 Releases 中的 `EFI-GU603ZM-mod-v1.zip`。
2. 解压后把 `EFI` 文件夹复制到 macOS 的 EFI 分区（建议先备份原 EFI）。
3. 重启，进入「系统设置 → 声音」，确认内建输出正常，逐个试四个扬声器。
4. 插入耳机确认自动切换。

**三码与隐私说明**

发布包中的序列号、主板序列号（MLB）、UUID 与网卡 ROM 已全部清空，`PlatformInfo → Automatic` 设为 `true`。首次开机时 OpenCore 会为你的机器自动生成专属三码，无需手动填写，也不会泄露原作者的机器信息。

**回退方法**

用你原来的 EFI 备份覆盖即可。若只想回退声卡改动：把 `config.plist` 的 `layout-id` 改回 97，并把 `AppleALC.kext/Contents/Info.plist` 恢复为原版（Releases 中同时提供原始 `Info.plist.original`）。

## Screenshots

以下截图均来自实机（ROG Zephyrus M16 2022 / GU603ZM），展示 EFI 在 macOS 下的实际运行情况。

### 系统概览

![macOS Tahoe 系统概览](<截屏2026-11-28 20.56.53.png>)
![系统软件信息：macOS 26.7.3](<截屏2026-11-27 20.44.26.png>)

### 声卡与麦克风

![声音输出：耳机 / HDMI 设备](<截屏2026-11-27 20.37.46.png>)
![声音输出：内置扬声器](<截屏2026-11-27 20.37.56.png>)
![声音输入：内置麦克风](<截屏2026-11-27 20.38.01.png>)
![系统信息：音频设备](<截屏2026-11-27 20.43.52.png>)
![HDA 音频输出与输入修复记录](<截屏2026-11-27 20.49.49.png>)

### 网卡

![系统信息：Realtek RTL8125 以太网](<截屏2026-11-27 20.43.59.png>)
![系统信息：Intel Wi-Fi 6 AX211](<截屏2026-11-27 20.44.22.png>)

### 传感器、功耗与控制中心

![iStat Menus：RTX 3060 GPU 状态](<截屏2026-11-27 20.50.23.png>)
![Intel Power Gadget：CPU 功耗 / 频率 / 温度](<截屏2026-11-27 21.24.08.png>)
![iStat Menus：温度 / 功耗 / 风扇](<截屏2026-11-28 17.20.09.png>)
![ROG 控制中心：风扇 / 神光同步 / 声音切换](<截屏2026-11-28 17.21.28.png>)

### 桌面

![桌面环境](<截屏2026-11-27 20.38.22.png>)

## System specification

| Item | Specification |
| --- | --- |
| Model | ROG Zephyrus M16 (2022) GU603ZM |
| CPU | Intel Core i7-12700H |
| GPU | Intel Iris Xe Graphics (96EU) |
| RAM | 24 GB 4800 MHz DDR5 |
| Storage (Windows 11) | 1 TB NVMe SSD (Samsung 980 PRO 1 TB) |
| Storage (macOS) | 512 GB NVMe SSD Micron_3400_MTFDKBA512TFH |
| Audio codec | Realtek ALC285 |
| Ethernet | Realtek RTL8125 |
| Wi-Fi / Bluetooth | Intel Wi-Fi 6 AX211 160 MHz |
| BIOS version | Latest |
| macOS version | Tahoe 26.7.3 (25G342) |

## What works

- [x] Intel Iris Xe Graphics (96EU)
- [x] Audio (ALC285)
- [x] Ethernet (RTL8125)
- [x] Wi-Fi (ForbiddenItlwm)
- [x] Bluetooth
- [x] USB ports (all ports mapped)
- [x] Battery status
- [x] Brightness control
- [x] Trackpad
- [x] Webcam
- [x] Microphone
- [x] Type-C
- [x] SD card
- [x] iMessage, FaceTime, App Store, iCloud

## What doesn't work

- [ ] HDMI (fixable later)
- [ ] Sleep / wake

## BIOS settings

Disable **Secure Boot**.

## Installation

1. Create a bootable USB with OpenCore.
2. Clone this repository to your EFI folder.
3. Generate your own SMBIOS (MacBookPro16,1) using GenSMBIOS and replace it in `config.plist`, or simply use OCAT to generate one. **Note:** the published EFI has all serial numbers, MLB, UUID and ROM cleared with `PlatformInfo → Automatic = true`, so OpenCore generates a unique set of three codes automatically on first boot — no manual entry needed and no personal data from the author is included.
4. Boot from the USB and install macOS.
5. After installation, mount the EFI partition of the SSD and copy the EFI folder from the USB to the SSD.
6. Reboot and enjoy your Hackintosh!

## Kexts used

| Kext | Version / note |
| --- | --- |
| Lilu | v1.7.3 |
| VirtualSMC | v1.3.9 |
| DisplayBrightness | v0.0.45 |
| AMFIAnchor | v0.1.2 |
| AMFIAnchorInjector | v1.0 |
| WhateverXe | v0.8.6 |
| AppleALC | v1.9.8 — 1.9.8-GU603ZM-alc285-tahoe (Yuuenn fork, layout 93, tweeter GPIO verbs added to ConfigData) |
| IntelSSTDMIC | v1.0.3 |
| SimpleHDA | v1.0.3 |
| HWPRequestFix | v0.3.0 — 12700H (6P+8E) |
| CpuTopologyRebuild | v2.0.4 |
| CpuTscSync | v1.1.3 |
| IntelBluetoothFirmware | v2.5.2 |
| BlueToolFixup | v2.7.3 |
| BTLEAdvFixup | v0.9.8 |
| ForbiddenItlwm | v0.7.0 a4 |
| NVMeFix | v1.1.4 |
| RestrictEvents | v1.1.7 |
| IntelPower | v0.1.0 — IntelPower + IORegistry publish |
| SMCBatteryManager | v1.3.9 |
| SMCLightSensor | v1.3.9 |
| SMCNvidiaGPU | v2.5 — SMCNvidiaGPU + IORegistry publish |
| SMCProcessor | v1.3.9 |
| SMCSuperIO | v1.3.9 |
| VoodooI2C | For ROG Zephyrus M16 (2022) GU603ZM |
| VoodooI2CHID | — |
| VoodooPS2Controller | — |
| AsusWmi | v0.3.1 — AsusWmi + IORegistry publish |
| AMFIPass | v1.4.1 |
| Applessd | v1.1 — SSD controller |

## Thanks

- OpenCore
- NULLMOTH
- Acidanthera
- Dortania
- OpCore-Simplify
- thanhnndev
- retropineaple
- Yuuenn
- zzzyy678

感谢 Hackintosh 社区所有人。
