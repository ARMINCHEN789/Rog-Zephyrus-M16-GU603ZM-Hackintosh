# Rog-Zephyrus-M16-GU603ZM-Hackintosh

**ASUS ROG Zephyrus M16 (2022) GU603ZM / 幻16 2022 — Hackintosh EFI · V2.0**

适用于 ASUS ROG Zephyrus M16（2022，GU603ZM：i7-12700H · Intel Iris Xe 96EU · RTX 3060 Laptop 6GB）的黑苹果 EFI。

> **V2.0 是跨度最大的一版**：Intel 核显从 WhateverXe（Metal 2）换成 **XeGfx 0.2.2-beta.1（Metal 4，V2.1 起已升级至 0.3.1）**；声卡改用 **IOAudioHDA 2.0.0**（免 layout-id，自动识别）；**睡眠全链路打通**；显卡传感器升级 **SMCNvidiaGPU 2.6.2**；独显驱动 **NullMoth NVIDIA 3.4.1** 双卡 Metal 4。
> 完整更新日志见 [Releases · v2.0](../../releases/tag/v2.0)，EFI 下载见 [Releases](../../releases)。

如果这个 EFI 对你有帮助，请给这个项目点个 Star。

---

## 简介

- 基于 **OpenCore 1.0.9 DEV（开发版）** 和 **macOS Tahoe 26.7.3 (25G342)**。
- 专为 ROG Zephyrus M16 (2022) GU603ZM 调校，硬件相近的笔记本可参考，但不保证通用。
- 仅用于学习 / 研究目的。使用造成的任何设备损坏，作者概不负责；使用前请阅读 OpenCore 文档。
- **三码已清空**：`SystemSerialNumber` / `MLB` / `SystemUUID` / `ROM` 全部为空，`PlatformInfo → Automatic = true`，首次启动由 OpenCore 自动生成专属三码，不泄露任何个人信息。

### 功能与改动说明

1. **Intel 核显：XeGfx 0.3.1 —— 从 Metal 2 升级到 Metal 4**

   V2.0 最大的亮点。核显驱动由 V1.4 的 WhateverXe 0.9.0 整体换代成 **XeGfx**（Linux i915 跑在 macOS 内核的 LinuxKPI 上 + Mesa ANV + NullMoth Metal 插件 / 着色器翻译器）：

   - **Metal 支持：Metal 2 → Metal 4**。本机系统信息显示 `Intel Xe Graphics`，**Metal 4**，动态显存 18432 MB，内置屏 1920×1200@165Hz，ARGB8888 24 位。
   - 视频引擎：H.264 / HEVC (Main, Main 10) / VP9 / AV1 硬解；H.264 / HEVC (8/10bit) 硬编码。
   - 显示：全刷新率 / 亮度 / 夜览 / 色彩配置 / HiDPI（可选）/ PSR1/DC5/DC6 面板省电。
   - **原作者**：`rodgod-rr` —— 项目地址：**<https://github.com/rodgod-rr/XeGfx-intel-drivers>**（*XeGfx Intel Graphics Driver for macOS*；上游 WTLIntelGfx / xegfx-g15-5530）。本项目只是使用者并致谢。
   - **EFI 里只有 `XeGfxWebKit.kext 1.0.0`**（OpenCore 侧引导器 + Safari GPU 进程放行）。真正的驱动 **必须另装系统盘包**：`XeGfx 0.3.1`（V2.0 首发为 0.2.2-beta.1）会把 `XeGfx.kext`、`XeGfxAccel.kext`、`XeGfxIntelFB.kext`、`XeGfxAGDC.kext` 装进 `/Library/Extensions/`，把 `NVMTLDriverXe.bundle`、`nvmtl-xe/` 装进 `/Library/GPUBundles/`。**只换 EFI 不装它，核显无加速！**
   - EFI 通过 `device-id=FFFF0000` 把核显喂给 XeGfx（XeGfx 只匹配这个假 ID），boot-args：`-xegfxteste xegfxboot=1 -xefbsleep xegfxpm=1 xeintelfbpower=229376`（+ `-allow3d -disablegfxfirmware`）。
   - **不要同时启用 WhateverXe / WhateverGreen / NootedBlue**；更换驱动后首次启动会编译着色器（较慢），之后走磁盘缓存；驱动加载时不要跑 `spindump` / `stackshot`。

   ![Intel Xe Graphics — Metal 4](<截屏2026-12-25 02.44.31.png>)

2. **NVIDIA RTX 3060 Laptop（Ampere / GA106）：NullMoth NVIDIA 3.4.1**

   - **Metal 4** 加速（Apple AIR → SPIR-V → NVK / NAK），6 GB GDDR6。
   - 驱动组成：`NVRM` / `NVAccel` / `NVRMFB` / `NVRMAGDC` 3.4.1，装在系统盘 `/Library/Extensions/`，通过 AuxKC 加载，**不在 EFI 里注入 NVRM**；同时提供 OpenGL（GL-on-Metal）、OpenCL、Core Image、Core ML。
   - EFI 侧配套：`NMTrust.kext 1.0.0`（保持代码签名开启，只放行 NullMoth 驱动文件）+ `AMFIPass.kext 1.4.1` + `amfi=0x80` + `amfi_get_out_of_my_way=0x1`；`NullMothSafe.efi` 提供救砖菜单（「Remove NVIDIA driver」/「Start once without NVIDIA driver」）。
   - NV boot-args：`nvfb=1 nvaccel=1 nvfbheads=4 gfxrst=4 -nvrmnoflip -nvkmsnosmooth nvrmgc6=1 nvrmaspm=1 nvrmacpibl=1 nvfbhidpi=1`。
   - 与核显原生双 GPU 共存：核显输出画面，独显跑计算/游戏，独显空闲进 GC6、播放视频不唤醒独显（详见 XeGfx 项目说明）。

3. **完美睡眠（S0ix / Modern Standby 全链路）**

   - `S0ixStandby.kext 0.10.23` + `SSDT-DEEPIDLE.aml`（`_SB.LPS0` / `_GPE.LXEN`）+ boot-args `-xefbsleep xegfxpm=1 -s0ixd3 xeintelfbpower=229376 -s0ixacnortc`。
   - 屏幕：XeGfx 的 `-xefbsleep` 接管 framebuffer 断电 / 恢复，合盖息屏、开盖亮屏不黑屏。
   - 独显休眠：`HybridPM.kext 1.0.0` + `AsusPlatform.kext 0.3.4`（AsusWmi + StrixDgpuGate / Claim / AccelHold）睡眠时给 RTX 3060 下电，配合 `nvrmgc6=1 nvrmaspm=1 nvrmacpibl=1` 空闲进 GC6 / RTD3（PCIe 降 Gen1、功耗个位数）。
   - 电池：`SSDT-BATFULL-GU603ZM.aml`（BAT0 满电校准，避免 100% 后反复充放）+ `SMCBatteryManager.kext 1.3.9`。
   - 结果：合盖 / 手动睡眠正常进低功耗，独显不再空转耗电，开盖 / 按键即唤醒，无睡死、无 30 秒黑屏。

4. **声卡：IOAudioHDA 2.0.0 —— 不再需要添加声卡 ID（layout-id）**

   - 直接驱动 Intel HDA 控制器（匹配 `0x8086` HDA 类设备），启动时自动探测 ALC285 与四喇叭（2 高音 + 2 低音炮）拓扑。
   - **旧版 SimpleHDA / AppleALC 的 `layout-id = 99`（早期 93/97）已从 DeviceProperties 删除**，不填也能四喇叭全响、耳机热插拔自动切换、麦克风正常。
   - 系统「声音」里内建输出显示 2 声道属正常：4 路由软件 DSP 在底层拆分，上层只交付 2 路逻辑立体声。

5. **显卡传感器：SMCNvidiaGPU 2.6.2 —— iStat Menus 映射**

   - 内置 **MacBookPro16,2 与 MacBookPro16,1** 两套机型的注入信息（本 EFI SMBIOS 为 MacBookPro16,2）。
   - SMC 键：`TG0D/TG0P/TG0d/TG0p`（GPU 温度）、`F2Ac/F3Ac`（GPU 双风扇转速）、`F2Mn/F2Mx/F2ID` 等风扇上下限与名称、`F0Ac/F1Ac`（CPU 风扇）、`TC0P…CUS1`（CPU 温度别名）、`PCPR/PCPT/PSTR/PGTR`（功率）。
   - 写入 GPU 加速器节点 `PerformanceStatistics`：`Core Clock(MHz)`、`Memory Clock(MHz)`、`Device Utilization %`、`Fan Speed(RPM)`、`Fan Speed(%)`、`Total Power(W)`、`vramUsedBytes`。
   - sysctl：`kern.nvgpustate / nvgpumodel / nvgputemp / nvgpupower / nvgpufan / nvgutil / nvgvramused / nvgvramtotal / nvggpcclk / nvgdramclk / nvgpstate / nvgpulayoutsrc` 等。
   - 内置 2.5.4 – 3.2 共 16 张 NVRM 绑定表；本机 3.4.1 走「读盘自动解析」（`nvsmcauto`）。实测读数：57°C / 10335 mW / 3200 RPM。

6. **Intel 无线网卡 AX211：ForbiddenItlwm 0.8.0（Wi-Fi 6E + AirDrop）**

   - `ForbiddenItlwm 0.8.0` + `BTLEAdvFixup 0.9.15` + `IntelBluetoothFirmware 2.5.4` + `BlueToolFixup 2.7.3`，走 macOS 原生 Wi-Fi 栈，不需要改系统 Apple Wi-Fi。
   - Wi-Fi 2.4/5GHz（实测 802.11ac 160MHz、PHY 1732 Mbps）；AirDrop / AWDL、Handoff、通用剪贴板、iMessage 推送、接力相机（`llw0`）、iPhone 个人热点接力。
   - boot-args 已带 `-btleadv`（必需）。**不要同时加载 AirportItlwm；不要启用 IntelBTPatcher（会 panic，已移除）；不要套用 OCLP Modern Wireless 补丁。**

7. **有线网卡：Realtek RTL8125 2.5GbE**

   - 不是 Intel。`Kernel → Patch` 保留 **29 条 `com.apple.driver.AppleEthernetRL` 二进制补丁**（laobamac）：保留硬件 MAC、关闭 AVB 强制 legacy 4DW 队列、legacy 中断、按 Device ID 区分 RTL8125/8126/8127、DMA 段 4 KiB 约束等，Tahoe 26 下原生驱动直接可用；`RTL812xLucy.kext` 仅保留文件、未启用。

8. **ROGcontrol 控制中心**

   - 经过修改后适配 12700H，并增加了键盘神光同步、键盘呼吸颜色等功能（原版只有单一颜色，只能调节亮度，无法调节颜色）。它基于 MHelper-0.3.1（<https://github.com/FranciumOS-org/MHelper>）与 RogControl 0.6.0（*ROG Control for macOS on the ASUS ROG Zephyrus G14 (GA403WM)*，原版仅支持 AMD CPU，<https://github.com/thanhnndev/rog-control-macos>）合并修改而成。ROGcontrol 已重新打包，加入中文语言包和内置扬声器与耳机的自动切换界面，并已通过认证。传感器部分使用修改的 `AsusPlatform.kext`（内含 AsusWmi），电源部分使用 12700H 专用的 `IntelPowerMSR.kext`。

9. **键盘、触控板与快捷键**

   - `VoodooI2C 2.9.1` + `VoodooI2CHID`；`BrightnessKeys.kext` 处理亮度快捷键；触控板可用。
   - 快捷键：F1–F5 与 M1–M4 已验证，F6–F12 尚未验证。

10. **雷电 / USB4 与其它**

    - `OpenUSB4.kext 0.8.0` 提供雷电 / USB4 支持（已在终端确认，但没有雷电设备可实测，待验证）。
    - `CpuTopologyRebuild 2.0.4`、`ForgedInvariant 1.5.0` 处理 12700H 大小核拓扑与机型伪装兼容；`Applessd.kext 1.1` 处理 M.2 NVMe。
    - OpenCore 引导与工具：`OpenCanopy.efi`（BsxM1 主题 + 中文标签）、`HfsPlus.efi`、`OpenRuntime.efi`、`ResetNvramEntry.efi`、`apfs_aligned.efi`、`NullMothSafe.efi`。

11. **kext 加载顺序**

    请勿更改 kext 的加载顺序，否则可能会出现各种问题。

12. **Windows 下的模式切换**

    在 Windows 系统下切换为混合模式（或确保独显未独占输出）后再进 macOS，核显输出 + 独显加速双卡都正常。

### V1.4 → V2.0 主要变化

| 项目 | V1.4 | V2.0 |
|---|---|---|
| Intel 核显 | WhateverXe 0.9.0（Metal 2） | **XeGfx 0.2.2-beta.1（Metal 4；V2.1 起升级至 0.3.1）** |
| 声卡 | SimpleHDA 1.0.4 + `layout-id=99` | **IOAudioHDA 2.0.0**（免 layout-id，自动识别 ALC285 四喇叭） |
| 睡眠 | 独显模式不省电 | **S0ixStandby 0.10.23 + SSDT-DEEPIDLE + `-xefbsleep -s0ix*`** 全链路 |
| 独显传感器 | SMCNvidiaGPU 2.5.1 | **SMCNvidiaGPU 2.6.2**（含 16,2 / 16,1 注入） |
| 独显驱动 | NullMoth 3.x | **NullMoth NVIDIA 3.4.1**（Metal 4） |
| 平台 / 电源 | AsusWmi 0.3.5 + StrixDgpuGate 0.2.12 | **AsusPlatform 0.3.4**、**HybridPM 1.0.0**、**ForgedInvariant 1.5.0** |
| 签名 / 安全 | AMFIAnchor ×2，AMFIPass 禁用 | **NMTrust 1.0.0** 放行驱动，**AMFIPass 1.4.1** 重新启用 |
| 蓝牙 / 无线 | IntelBluetoothFirmware 2.5.2 · BTLEAdvFixup 0.9.14 | **2.5.4** · **0.9.15** · ForbiddenItlwm 0.8.0 |
| ACPI | 12 个 | 10 个：新增 **SSDT-BUS0**、**SSDT-DEEPIDLE**、**SSDT-BATFULL**；裁掉 DSDT / ALS0 / PNLF / SBUS / TcssTBT4 |
| DeviceProperties | 8 组 | 仅 3 组：`acpi-wake-type`、`controller-polling`、核显 `device-id=FFFF0000` |

---

## Introduction (English)

**ASUS ROG Zephyrus M16 (2022) GU603ZM — Hackintosh EFI · V2.0**

This repository contains the OpenCore EFI folder for the ASUS ROG Zephyrus M16 (2022) GU603ZM (i7-12700H, Intel Iris Xe 96EU, RTX 3060 Laptop 6GB) running macOS 26.7.3 Tahoe. It is designed for this laptop only; use at your own risk.

Highlights of V2.0:

- **Intel iGPU — XeGfx 0.3.1, Metal 4** (upgraded from WhateverXe / Metal 2; V2.0 shipped with 0.2.2-beta.1). Linux i915 on LinuxKPI + Mesa ANV + NullMoth's Metal plugin/translator. Original project by **rodgod-rr**: <https://github.com/rodgod-rr/XeGfx-intel-drivers>. Only `XeGfxWebKit.kext` is in the EFI; the driver itself **must be installed into `/Library/Extensions` + `/Library/GPUBundles` from the upstream package**.
- **dGPU — NullMoth NVIDIA 3.4.1** (RTX 3060 Laptop, Metal 4, system-disk kexts + `NMTrust` + `AMFIPass` + `NullMothSafe.efi`).
- **Sleep fully working** — `S0ixStandby` + `SSDT-DEEPIDLE` + `SSDT-BATFULL`, `HybridPM` + `AsusPlatform` dGPU gating, `nvrmgc6/nvrmaspm/nvrmacpibl`.
- **Audio — IOAudioHDA 2.0.0** auto-detects ALC285 and the 4-speaker layout; **no `layout-id` needed anymore**.
- **GPU sensors — SMCNvidiaGPU 2.6.2** for iStat Menus (MacBookPro16,2 & MacBookPro16,1 injection).
- **Wi-Fi/BT — ForbiddenItlwm 0.8.0 + BTLEAdvFixup 0.9.15** (AX211, Wi-Fi 6E + AirDrop); Ethernet RTL8125 via 29 `AppleEthernetRL` patches.
- **Three codes cleared**: serial / MLB / UUID / ROM are empty and `PlatformInfo → Automatic = true`; OpenCore generates a unique set on first boot.

The EFI is for educational purposes only. The author is not responsible for any damage. Read the OpenCore documentation first.

---

## OpenCore version

| Item | Version |
| --- | --- |
| OpenCore | 1.0.9 DEV（开发版） |
| macOS | Tahoe 26.7.3 (25G342) |
| SMBIOS | MacBookPro16,2 |

## Screenshots

以下截图均来自实机（ROG Zephyrus M16 2022 / GU603ZM）。

### Intel 核显（Metal 4）

![Intel Xe Graphics — Metal 4](<截屏2026-12-25 02.44.31.png>)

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
| CPU | Intel Core i7-12700H (6P + 8E) |
| iGPU | Intel Iris Xe Graphics (Alder Lake-H, 96EU) — XeGfx, Metal 4 |
| dGPU | NVIDIA GeForce RTX 3060 Laptop GPU (Ampere, 6 GB GDDR6) — NullMoth, Metal 4 |
| RAM | 24 GB 4800 MHz DDR5 |
| Display | 16" 1920×1200 WUXGA 165 Hz |
| Storage (Windows 11) | 1 TB NVMe SSD (Samsung 980 PRO 1 TB) |
| Storage (macOS) | 512 GB NVMe SSD Micron_3400_MTFDKBA512TFH |
| Audio codec | Realtek ALC285 (4 speakers: 2 tweeters + 2 woofers) |
| Ethernet | Realtek RTL8125 2.5GbE |
| Wi-Fi / Bluetooth | Intel Wi-Fi 6E AX211 160 MHz |
| BIOS version | Latest |
| macOS version | Tahoe 26.7.3 (25G342) |

## What works

- [x] Intel Iris Xe Graphics (96EU) — XeGfx, **Metal 4**
- [x] NVIDIA GeForce RTX 3060 Laptop GPU — NullMoth, **Metal 4**
- [x] Sleep / wake (S0ix)
- [x] Audio (ALC285, 4 speakers + headphone auto-switch, no layout-id)
- [x] Ethernet (RTL8125 2.5GbE)
- [x] Wi-Fi (ForbiddenItlwm) + Bluetooth
- [x] AirDrop / Handoff / Instant Hotspot
- [x] USB ports
- [x] Battery status
- [x] Brightness control
- [x] Trackpad
- [x] Webcam
- [x] Microphone
- [x] Type-C / USB4
- [x] SD card
- [x] iMessage, FaceTime, App Store, iCloud
- [x] GPU sensors in iStat Menus

## What doesn't work

- [ ] HDMI output (not verified yet)

## BIOS settings

Disable **Secure Boot** (and keep the GPU in hybrid mode if you switch to Windows).

## Installation

1. Download the latest `EFI-GU603ZM-v2.0.zip` from [Releases](../../releases) and unzip it.
2. **Install the system-disk drivers first** (they are NOT inside the EFI):
   - **XeGfx 0.3.1**: get the package from <https://github.com/rodgod-rr/XeGfx-intel-drivers/releases>, then follow its `INSTALL.md` (`sudo bash instalar.sh ensaio` → `sudo ADHOC=1 bash instalar.sh instalar`; undo with `sudo bash instalar.sh voltar`).
   - **NullMoth NVIDIA 3.4.1**: verify `/Library/Extensions/NVRM`, `NVAccel`, `NVRMFB`, `NVRMAGDC` are 3.4.1 (this EFI is tuned for 3.4.1).
3. Mount the ESP, **back up your existing EFI folder**, then copy the unzipped `EFI` folder onto the ESP (replace).
4. Reboot (first boot after changing drivers may compile shaders and feel slow; Reset NVRAM if needed).
5. Verify:
   - Graphics: System Information → Graphics/Displays shows `Intel Xe Graphics` (Metal 4) + `NVIDIA GeForce RTX 3060 Laptop GPU` (Metal 4).
   - Audio: all four speakers play; headphones auto-switch.
   - Wireless: Wi-Fi + AirDrop.
   - Sensors: `sysctl kern.nvgputemp kern.nvgpupower kern.nvgpufan`, iStat shows GPU temp/fans/power.
   - Sleep: close lid → fans stop → open lid → screen wakes.

## Rollback

- Restore the EFI folder you backed up, or download a previous release.
- XeGfx only: `sudo bash instalar.sh voltar` (restores the original auxiliary kernel collection).
- dGPU problems: use `NullMothSafe.efi` in the OpenCore boot menu → “Remove NVIDIA driver” / “Start once without NVIDIA driver”.

## Kexts used (V2.0)

| Kext / component | Version | Location |
| --- | --- | --- |
| OpenCore | 1.0.9 DEV（开发版） | EFI/OC |
| Lilu | 1.7.3 | EFI |
| VirtualSMC | 1.3.9 | EFI |
| XeGfxWebKit | 1.0.0 | EFI |
| XeGfx (system disk) | 0.3.1 | /Library/Extensions |
| NullMoth NVIDIA (system disk) | 3.4.1 | /Library/Extensions |
| SMCNvidiaGPU | 2.6.2 | EFI |
| IOAudioHDA | 2.0.0 | EFI |
| AsusPlatform | 0.3.4 | EFI |
| HybridPM | 1.0.0 | EFI |
| IntelPowerMSR | 0.2.0 | EFI |
| ForgedInvariant | 1.5.0 | EFI |
| CpuTopologyRebuild | 2.0.4 | EFI |
| NMTrust | 1.0.0 | EFI |
| AMFIPass | 1.4.1 | EFI |
| BrightnessKeys | 1.0.4 | EFI |
| ForbiddenItlwm | 0.8.0 | EFI |
| IntelBluetoothFirmware | 2.5.4 | EFI |
| BlueToolFixup | 2.7.3 | EFI |
| BTLEAdvFixup | 0.9.15 | EFI |
| S0ixStandby | 0.10.23 | EFI |
| OpenUSB4 | 0.8.0 | EFI |
| Applessd | 1.1 | EFI |
| VoodooI2C / VoodooI2CHID | 2.9.1 / 1.0 | EFI |
| NVMeFix | 1.1.4 | EFI |
| RestrictEvents | 1.1.7 | EFI |
| SMCBatteryManager / SMCLightSensor | 1.3.9 | EFI |
| RTL812xLucy | 1.1.4 (disabled) | EFI |
| SMCProcessor / SMCSuperIO | 1.3.9 (disabled) | EFI |

## Notes

- Do not change the kext load order.
- `boot-args` already include `-btleadv`, XeGfx, NullMoth and S0ix parameters; if `NVRAM → Delete` lists `boot-args`, keep it consistent.
- V2.1.1 `boot-args` (full value, `-s0ixacnortc` newly added): `-lilubetaall -btleadv -allow3d -disablegfxfirmware -ibtcompatbeta ctrsmt=full revpatch=sbvmm,cpuname amfi_get_out_of_my_way=0x1 amfi=0x80 smcbeta -no_compat_check gfxrst=4 -nvrmnoflip keepsyms=1 nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth nvrmgc6=1 nvrmaspm=1 ipc_control_port_options=0 nvrmacpibl=1 nvfbhidpi=1 -xegfxteste xegfxboot=1 -xefbsleep xegfxpm=1 -s0ixd3 xeintelfbpower=229376 -s0ixacnortc` — see [V2.1.1 release](../../releases/tag/v2.1.1).
- `SMCNvidiaGPU` binding tables are matched to the NVRM binary; other NVRM versions fall back to on-disk parsing (sensors empty if parsing fails; harmless).
- This EFI is only for GU603ZM (2022 幻16, i7-12700H + RTX 3060); do not use it on different hardware.

## Thanks

- [OpenCore](https://github.com/acidanthera/OpenCorePkg) / [Acidanthera](https://github.com/acidanthera) / [Dortania](https://dortania.github.io)
- **rodgod-rr — [XeGfx-intel-drivers](https://github.com/rodgod-rr/XeGfx-intel-drivers)**（Intel 核显 Metal 4；上游 watchthelight-labs/WTLIntelGfx、gupaixao/xegfx-g15-5530）
- NullMoth — [nvidia-macos-driver](https://github.com/nullmoth/nvidia-macos-driver)
- zzzyy678 — SMCNvidiaGPU
- retropineaple — ForbiddenItlwm
- laobamac — AppleEthernetRL patches
- Chris1111 — IOAudioHDA
- labrouss — S0ixStandby
- thanhnndev — ROG Control
- [FranciumOS-org/MHelper](https://github.com/FranciumOS-org/MHelper)
- Yuuenn、OpCore-Simplify
- 感谢 Hackintosh 社区所有人。
