# Rog-Zephyrus-M16-GU603ZM-Hackintosh

ASUS Rog Zephyrus M16(2022) GU603ZM



Hackintosh EFI Folder for ASUS Rog Zephyrus M16(2022) GU603ZM

适用于ASUS Rog 幻 M16(2022) GU603ZM 的黑苹果EFI文件夹。


如果这个EFI对你有帮助，请给一颗星


Introduction

此存储库包含 Rog Zepyrus M16 (2022)GU603ZM Hackintosh的EFI文件夹。
此EFI文件夹基于OpenCore 1.0.9和macOS Tahou 26.7.3(25G342)版。
这个EFI文件夹是专门为Rog Zepyrus M16 (2022)GU603ZM设计的，但它也可以用于其他具有类似硬件的笔记本电脑。
此EFI文件夹仅用于教育目的。对于您的设备造成的任何损坏，我概不负责。在使用此EFI文件夹之前，
请先阅读OpenCore文档


1，rog-v25-package包括三个改过的驱动AsusWmi.kext，IntelPower.kext，
SMCNvidiaGPU.kext以便让iStat 看起来正常
2，ROGcontrol是经过修改的适合12700H的控制中心，并且增加了键盘的神光同步，
还有键盘呼呼吸颜色等等（原版只有一个颜色固定能调亮度，但是调节不了颜色），
后面用MHelper-0.3.1（https://github.com/FranciumOS-org/MHelper）
和RogContril0.6.0版本（ROG Control for macOS on the ASUS ROG Zephyrus G14 (GA403WM)）
来合并修改的，并且原版只支持AMD的CPU（https://github.com/thanhnndev/rog-control-macos）
ROGcontrol重新打包并添加了中文语言包，添加了自动切换内置扬声器和耳机的界面，已经认证成功，
传感器来WorkBuddy的AsusWmi.kext修改版和12700H专用电源和IntelPower.kext修改版，
3，修改了IntelSSTDMIC.kext为Alder Lake12代平台专用，
4，添加ROG Zephyrus M16 (GU603ZM)专用声卡ID，layout-id：97 已经包含在EFI的AppleALC里面了。
现在内置扬声器4个喇叭正常工作，插入耳机接口声音正常，声音直接加载到耳机。
5，SMCNvidiaGPU 为修改版，SMCNvidiaGPU.kext增加为2.5版本，让iStst Menus正常工作
读取数据，因为没改之前风扇是没有显示的，功耗什么的都显示不正确，原版应该是适合桌面版本的。
6，添加注入雷电设备的属性，让雷电设备正常工作，在终端已经确认，但无雷电设备可测试（有待验证）
7，键盘触控板工作正常，并在DeviceProperties添加触控板设备的属性。不然触控无法工作。
8，键盘快捷键已实现，F1——F5已经验证，M1-M4快捷键已经验证，后面的F6-F12未经验证（有待考察）
9，kext驱动顺序不要变，不然或多或少会出现一些问题。
10，HWPRequestFix-0.3.0-12700H为12700H专用，最大睿频：4.7 GHz（P 核）/ 3.5 GHz（E 核）显示正常
11，AMFIAnchor.kext，AMFIAnchorInjector.kext数字签名必要条件WhateverXe才能工作正常。
进入系统后安装WhateverXe-Graphics-0.4.5.pkg,不然无法工作
12，在win系统下切换为混合模式，进来就是intel显卡，安装驱动包后，显示正常。
13，未能完成睡眠工作，在混合模式下睡眠显示正常，但在独显模式下不能正真省电,风扇还是会转！！！


OpenCore Version

OpenCore: 1.0.9
macOS: Tahou 26.7.3(25G342)

Image

以下截图均来自实机（ROG Zephyrus M16 2022 / GU603ZM），展示 EFI 在 macOS 下的实际运行情况。

**系统概览**

![macOS Tahoe 系统概览](<截屏2026-11-28 20.56.53.png>)
![系统软件信息：macOS 26.7.3 / OpenCore](<截屏2026-11-27 20.44.26.png>)

**声卡与麦克风**

![声音输出：耳机 / HDMI 设备](<截屏2026-11-27 20.37.46.png>)
![声音输出：内置扬声器](<截屏2026-11-27 20.37.56.png>)
![声音输入：内置麦克风](<截屏2026-11-27 20.38.01.png>)
![系统信息：音频设备](<截屏2026-11-27 20.43.52.png>)
![HDA 音频输出与输入修复记录](<截屏2026-11-27 20.49.49.png>)

**网卡**

![系统信息：Realtek RTL8125 以太网](<截屏2026-11-27 20.43.59.png>)
![系统信息：Intel Wi-Fi 6 AX211](<截屏2026-11-27 20.44.22.png>)

**传感器、功耗与控制中心**

![iStat Menus：RTX 3060 GPU 状态](<截屏2026-11-27 20.50.23.png>)
![Intel Power Gadget：CPU 功耗 / 频率 / 温度](<截屏2026-11-27 21.24.08.png>)
![iStat Menus：温度 / 功耗 / 风扇](<截屏2026-11-28 17.20.09.png>)
![ROG 控制中心：风扇 / 神光同步 / 声音切换](<截屏2026-11-28 17.21.28.png>)

**桌面**

![桌面环境](<截屏2026-11-27 20.38.22.png>)

System Specification

Model: Rog Zephyrus M16(2022) Gaming Laptops GU603ZM
CPU: Intel Core i7-12700H
GPU: Intel Iris Xe Graphics（96EU）
RAM: 24 GB 4800 MHz DDR5
Storage: 1TB NVMe SSD (CSamsung SSD 980 PRO 1TB)For Windows 11,
512G NVMe SSD Micron_3400_MTFDKBA512TFH For macOS
Audio Codec: Realtek ALC285
Ethernet: Realtek RealtekRTL8125
Wi-Fi/BT: Intel(R) Wi-Fi 6 AX211 160MHz
BIOS Version: latest
macOS Version: Tahou 26.7.3(25G342)


What works

 Intel Iris Xe Graphics（96EU）
 Audio (ALC285) 
 Ethernet (RTL8125)
 Wi-Fi: ForbiddenItlwm
 Bluetooth
 USB Ports (Mapped All Ports)
 Battery Status
 Brightness Control
 Trackpad 
 Webcam 
 Microphone 
Type-C 
SD Card 
 iMessage, FaceTime, App Store, iCloud

What doesn't work

 HDMI (Fixable later)
 sleep/Wake 
 
 
BIOS Settings

Disable:
Secure Boot


Installation

Create a bootable USB with OpenCore
Clone this repository to your EFI folder
Generate your own SMBIOS (MacBookPro16,1) 
using GenSMBIOS and replace it in config.plist or simply use OCAT to generate one
Boot from the USB and install macOS
After installation, mount the EFI partition
 of the SSD and copy the EFI folder from the USB to the SSD
Reboot and enjoy your Hackintosh!


Kext Used

Lilu  v1.7.3
VirtualSMC  v1.3.9
DisplayBrightness v0.0.45
AMFIAnchor  v0.1.2
AMFIAnchorInjector  v1.0
WhateverXe  v0.8.6
AppleALC  V1.9.8 | 1.9.8-GU603ZM-alc285-tahoe (Yuuenn fork, layout 97)
IntelSSTDMIC  v1.0.3
SimpleHDA  v1.0.3
HWPRequestFix  v0.3.0 | 12700H(6P+8E)
CpuTopologyRebuild v2.0.4
CpuTscSync   v1.1.3
IntelBluetoothFirmware  v2.5.2
BlueToolFixup v2.7.3
BTLEAdvFixup  v0.9.8
ForbiddenItlwm v0.7.0 a4
NVMeFix  v1.1.4
RestrictEvents  V1.1.7
IntelPower  V 0.1.0| IntelPower + IORegistry publish
SMCBatteryManager  V1.3.9
SMCLightSensor V1.3.9
SMCNvidiaGPU  V2.5 |SMCNvidiaGPU+ IORegistry publish
SMCProcessor  V1.3.9
SMCSuperIO  V1.3.9
VoodooI2C   For  Rog Zephyrus M16(2022) Gaming Laptops GU603ZM
VoodooI2CHID 
VoodooPS2Controller
AsusWmi  V0.3.1 AsusWmi + IORegistry publish
AMFIPass  v1.4.1
Applessd  v1.1 SSD Controller


Thanks

OpenCore
NULLMOTH
Acidanthera
Dortania
OpCore-Simplify
thanhnndev
retropineaple
Yuuenn 
zzzyy678


感谢Hackintosh社区所有人，
# ASUS-Rog-Zepyhrus-M16-GU603ZM
