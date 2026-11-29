# Dell G15 5511 · Hackintosh EFI (OpenCore)

Dell G15 5511 的黑苹果 OpenCore 引导配置，已在本机实测可引导 **macOS 15 (Sequoia)**，并配套 NullMoth NVIDIA 驱动解决 RTX 3060 的图形输出。

> 这份配置只对 **G15 5511 / i7-11800H / HM570** 这套硬件负责。同型号不同批次（网卡、NVMe、屏幕）可能需要微调，请勿直接用于其它机型。
> 注意：需要在BIOS里关闭核显才能正常使用nullmoth的NVIDIA驱动，详细请见https://nullmothsystems.com/zh/nvidia。

---

## 机型与系统

| 项目 | 内容 |
| --- | --- |
| 机型 | Dell G15 5511 |
| 平台 / 芯片组 | Laptop / Intel HM570 |
| CPU | 11th Gen Intel Core i7-11800H（Tiger Lake-H，8 核） |
| 独显 | NVIDIA GeForce RTX 3060 Laptop GPU（`10DE:2560`，`PciRoot(0x0)/Pci(0x1,0x0)/Pci(0x0,0x0)`） |
| 核显 | Intel UHD Graphics（`8086:9A60`，`PciRoot(0x0)/Pci(0x2,0x0)`） |
| 无线 | Intel Wi-Fi 6 AX201 160MHz（`8086:43F0`） |
| 有线 | Killer E2600 Gigabit Ethernet（`10EC:2600`） |
| 存储 | NVMe（Samsung PM981a / SK hynix PC711） |
| 内屏 | LGD06D7（由 Intel 核显驱动） |
| SMBIOS | `MacBookPro16,2` |
| 引导 | OpenCore（UEFI，`SecureBootModel = Disabled`） |
| macOS | 15.x |

---

## 目录结构

```
.
├── EFI/                        # 直接放到 ESP 分区根目录
│   ├── BOOT/
│   │   └── BOOTx64.efi
│   └── OC/
│       ├── ACPI/               # 9 个 SSDT
│       ├── Drivers/            # HfsPlus / OpenCanopy / OpenRuntime / ResetNvramEntry
│       ├── Kexts/              # 36 个 kext
│       ├── Resources/          # OpenCanopy 主题资源
│       ├── Tools/
│       │   └── NullMothSafe.efi
│       ├── OpenCore.efi
│       └── config.plist
├── .gitattributes
├── .gitignore
└── README.md
```

> 本仓库**只包含 EFI**，不含 NullMoth NVIDIA 驱动（约 252 MB，超出 GitHub 单文件 100 MB 限制）。驱动请到 [nullmothsystems.com/zh/nvidia](https://nullmothsystems.com/zh/nvidia) 获取。
>
> 不想用 git 的话，[Releases](../../releases) 页有打包好的 `Dell-G15-5511-EFI-v1.0.zip`，解压后就是完整的 `EFI` 目录，可直接拖到 ESP 分区。

---

## 目前状况：

- 1.WIFI正常工作（原厂AX201无线网卡），有线网卡工作正常。
- 2.Aidrop仅支持mac向其他设备投送，向mac投送只能搜索到，无法投送。
- 3.Nullmoth可以正常工作。
- 4.声卡耳机/扬声器正常。
- 5.麦克风工作不正常。
- 6.内屏亮度调节正常。
- 7.USB MAP已做好，所有USB正常。

---

## 使用方法

1. 准备一个 ≥16 GB 的 U 盘，用 `diskpart` 或「磁盘管理」格式化为 **FAT32** 并分配盘符。
2. 把本仓库的 `EFI` 文件夹整体复制到 U 盘根目录（最终路径应为 `U盘:\EFI\BOOT\bootx64.efi`）。
3. 进 BIOS：
   - 关闭 **Secure Boot**
   - 启动模式设为 **UEFI Only**
   - 如遇引导卡住，可尝试关闭 **VT-d**（或在 config 中启用 `DisableIoMapper`）
   - 保存后从 U 盘启动，OpenCanopy 菜单出现即成功
4. 安装 macOS，首次进系统后：
   - 用 **OpenCore Configurator / ProperTree** 打开 `EFI/OC/config.plist`，按需换成你自己的序列号（见下节）
   - 把 `EFI` 从 U 盘搬到硬盘 ESP，替换掉原来的 `EFI` 目录
5. 安装 NVIDIA 驱动：详见https://nullmothsystems.com/zh/nvidia

---

## 已包含组件

**ACPI（9）**

`SSDT-EC` `SSDT-GPI0` `SSDT-MCHC` `SSDT-PLUG` `SSDT-RTCAWAC` `SSDT-SBUS` `SSDT-USB-Reset` `SSDT-USBX` `SSDT-XOSI`

**Kexts（36）**

| 类别 | Kext |
| --- | --- |
| 基础库 | `Lilu` `VirtualSMC` `WhateverGreen` `AMFIPass` |
| 传感器 | `SMCProcessor` `SMCSuperIO` `SMCBatteryManager` `SMCDellSensors` `SMCLightSensor` |
| 电源 / 性能 | `CPUFriend` `CPUFriendDataProvider` `NVMeFix` |
| 音频 | `AppleALC` `NMHDA` |
| 输入 | `VoodooPS2Controller` `VoodooI2C` `VoodooI2CHID` `BrightnessKeys` |
| 无线 / 蓝牙 | `AirportItlwm-Ventura` `itlwm` `ForbiddenItlwm` `IO80211FamilyLegacy` `IOSkywalkFamily` `IntelBluetoothFirmware` `IntelBTPatcher` `BlueToolFixup` `BTLEAdvFixup` |
| 有线 | `RealtekRTL8111` |
| USB | `USBToolBox` `UTBDefault` `UTBMap` `XHCI-unsupported` |
| 其他 | `RestrictEvents` `ECEnabler` `PC711Probe` |

**Drivers（4）**：`HfsPlus.efi` `OpenCanopy.efi` `OpenRuntime.efi` `ResetNvramEntry.efi`
**Tools（1）**：`NullMothSafe.efi`

### 组件来源

本仓库再分发了多个第三方项目编译出的二进制。如需源码或报告问题，请回到上游：

| 组件 | 上游仓库 |
| --- | --- |
| `OpenCore.efi`、`BOOTx64.efi`、`Drivers/*`、`Resources/*` | [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) |
| `Lilu` | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) |
| `VirtualSMC` 及其插件（`SMCProcessor` / `SMCSuperIO` / `SMCBatteryManager` / `SMCDellSensors` / `SMCLightSensor`） | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) |
| `WhateverGreen`、`AppleALC`、`CPUFriend`、`NVMeFix`、`RestrictEvents`、`BrightnessKeys` | [acidanthera](https://github.com/acidanthera) 各对应仓库 |
| `AirportItlwm` / `itlwm` / `ForbiddenItlwm` / `IO80211FamilyLegacy` / `IOSkywalkFamily` | [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm) |
| `IntelBluetoothFirmware`、`IntelBTPatcher`、`BlueToolFixup` | [OpenIntelWireless](https://github.com/OpenIntelWireless)、[acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) |
| `VoodooI2C` / `VoodooI2CHID`、`VoodooPS2Controller` | [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)、[acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) |
| `USBToolBox`、`UTBDefault`、`UTBMap` | [USBToolBox](https://github.com/USBToolBox/tool) |
| `AMFIPass` | [dhinakg/AMFIPass](https://github.com/dhinakg/AMFIPass) |
| `RealtekRTL8111` | [Mieze/RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X) |
| `ACPI` 下的 SSDT | 社区常用补丁集，按需自行核对 |

各组件的许可协议以对应上游仓库的 `LICENSE` 文件为准（OpenCore 系多为 BSD-3-Clause，无线 / 蓝牙相关 Kext 多为 GPL-2.0）。再分发这些二进制时请保留本来源说明，这是 GPL 类项目的合规要求。

---

## 序列号与 iServices

`config.plist` 位于 `PlatformInfo > Generic`（约第 1340 行）的几个字段决定了这台机器的「身份」：

| 字段 | 说明 |
| --- | --- |
| `SystemSerialNumber` | 机器序列号 |
| `MLB` | 主板序列号 |
| `SystemUUID` | 硬件 UUID |
| `ROM` | 网卡 MAC（`data` 类型） |
| `SystemProductName` | `MacBookPro16,2` |

**这些值是与 Apple 服务器交互的身份凭据，公开后可能被他人占用，导致 iMessage / iCloud 异常。** 如果你打算公开这个仓库，请按下面方式换成随机生成的一套：

1. 用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成 `MacBookPro16,2` 的 `Serial / MLB / SmUUID`
2. `ROM` 用有线网卡的 MAC（`RealtekRTL8111` 的地址），以十六进制 `data` 写入
3. 填好后先在本地验证 iMessage 是否可用，再决定要不要提交

本仓库公开版本的这几个字段已替换为占位值，**直接使用不会损坏系统，但 iServices 需要你自己填**。

---

## 安全提示：SIP 与 AMFI

为了加载未签名驱动，本配置在 `config.plist` 中做了以下取舍，你需要知道它意味着什么：

| 设置 | 值 | 影响 |
| --- | --- | --- |
| `NVRAM > boot-args` 中的 `csr-active-config` | `0xFFF` | **系统完整性保护（SIP）完全关闭** |
| `boot-args` 中的 `amfi=0x80`、`amfi_get_out_of_my_way=0x1` | 已启用 | **绕过 AMFI，允许未签名内核扩展** |

结果是这台机器长期处于系统防护被削弱的状态，运行来源不明软件的风险高于普通 macOS 安装。请只在你清楚并接受这个取舍时使用；不需要独显驱动时可以移除这些参数后再引导。

---

## 已知情况

- 独显 RTX 3060 依赖 NullMoth 驱动，非 Apple 原生支持，升级 macOS 大版本前请先确认驱动兼容性。
- `config.plist` 的若干历史快照（`config.plist.before-*` / `config.plist.nullmoth-*`）含真实序列号，已从仓库中剔除，只保留当前这一份。
- 无线方案为 `itlwm` + `HeliPort`
- 目前核显没有驱动，使用需要在BIOS里关闭核显。

## 免责声明

配置按「现状」提供，不保证在你的机器上零故障。刷写 ESP 前请务必备份原有 `EFI`，并准备好可回滚的 U 盘引导。因使用本配置造成的任何数据丢失或硬件问题，作者不承担责任。
