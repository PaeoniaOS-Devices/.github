**English** | [简体中文](https://github.com/PaeoniaOS-Devices/.github/blob/main/profile/README.zh-CN.md)

<p align="center">
  <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/paeonia-icon.svg" width="72" height="72" alt="PaeoniaOS Emblem" />
</p>

<h1 align="center">PaeoniaOS-Devices</h1>

<p align="center">
  Chipset BSPs, Linux kernel patch stacks, and board overlays for running HarmonyOS &amp; OpenHarmony on non-native hardware
</p>

<p align="center">
  <a href="https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml"><img alt="CI" src="https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml/badge.svg" /></a>
  <a href="https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md"><img alt="Zero Blobs" src="https://img.shields.io/badge/Vendor_Blobs-0_Bytes-23644C" /></a>
  <a href="https://paeoniaos.com/devices/"><img alt="Docs" src="https://img.shields.io/badge/Docs-paeoniaos.com-D62846" /></a>
</p>

<p align="center">
  <a href="https://github.com/PaeoniaOS/PaeoniaOS"><strong>PaeoniaOS/PaeoniaOS</strong></a> |
  <a href="https://paeoniaos.com/devices/">Device Portal</a> |
  <a href="https://github.com/PaeoniaOS/devices/blob/main/PORTING-MATRIX.md">Porting Matrix</a> |
  <a href="https://github.com/PaeoniaOS-Devices/.github/blob/main/TEAM-GOVERNANCE.md">Team Governance</a> |
  <a href="https://github.com/PaeoniaOS/.github/blob/main/DEVICE-GUIDELINES.md">Porting Guidelines</a>
</p>

> [!NOTE]
> **Bringing HarmonyOS to more devices.** PaeoniaOS is **not a standalone operating system** or distribution. Public repositories here host source code, manifests, and pure-text DeviceTree overlays only, with zero vendor firmware or commercial images. See [`PaeoniaOS/.github/LEGAL.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md).

## `2+2` Porting Architecture & Workspace Sync

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-light.svg" />
    <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-light.svg" alt="PaeoniaOS 2+2 Porting Architecture and Workspace Workflow" width="100%" />
  </picture>
</p>

## How `PaeoniaOS-Devices` Is Organized

- **Clean split from shared core**: Cross-silicon runtime, recovery, tooling, and driver pools live under [`PaeoniaOS`](https://github.com/PaeoniaOS); chipset and device repositories live here without duplicating shared code.
- **`2+2` repository layout**: Each chipset family uses `<vendor>-<soc>-bsp` (`Apache-2.0`) and `<vendor>-<soc>-kernel` (`GPL-2.0-only`). Each device pairs `<brand>-<codename>-overlay` (`Apache-2.0`) with a permanently private `<brand>-<codename>-firmware` quarantine repo. Cross-generation vendor modules share `<vendor>-common` (such as `qualcomm-common`).
- **Transparent reading & scoped writing**: `@PaeoniaOS-Devices/team-all-porters` grants `triage` read visibility across all **47/47 active private repositories**, while `maintain` write access stays scoped to each `team-<vendor>-<soc>`. Every `.github/CODEOWNERS` file assigns single maintainers so teams can be `@`-mentioned on demand without org-wide review emails.
- **Two build workflows**: Supports both the **Native OHOS `BUILD.gn` Symlink** layout and **Route B (Local BYOF)** overlay builds. Private incubation repos run `reusable-hygiene-gate.yml@main` with `incubation_mode: true` and graduate to `Public` only through a clean zero-binary history export.
- **Maintainer autonomy**: Scaffolds remain empty until each device maintainer chooses to migrate their own code with full original Git authorship.

## Active Silicon Families (9 SoCs / 13 Devices)

See the full roster in [`PaeoniaOS/devices/PORTING-MATRIX.md`](https://github.com/PaeoniaOS/devices/blob/main/PORTING-MATRIX.md).

| Chipset Platform (SoC) | Userspace BSP (`Apache-2.0`) | Kernel & DeviceTree (`GPL-2.0-only`) | Active Devices |
| :--- | :--- | :--- | :--- |
| **Xiaomi `XRING O1`** | [`xiaomi-xring-o1-bsp`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp) | [`xiaomi-xring-o1-kernel`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-kernel) | Xiaomi 15S Pro (`dijun`, Stage 3), Xiaomi Pad 7 Ultra (`jinghu`), Xiaomi Pad 7S Pro 12.5 (`violin`) |
| **HiSilicon `Charlotte`** | [`hisilicon-charlotte-bsp`](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-bsp) | [`hisilicon-charlotte-kernel`](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-kernel) | Huawei Qingyun L420x (`qingyun-l420x`, Stage 1), Huawei MatePad Air 2024 (Soft Light Edition) (`bky-w20n`, Stage 3) |
| **Qualcomm Snapdragon** | `qualcomm-{sm8850,sm8550,sm8250,sdm660}-bsp` + `qualcomm-common` | `qualcomm-{sm8850,sm8550,sm8250,sdm660}-kernel` | OnePlus Pad 3 Pro (`opd2513`), Honor WIN (`aap-an00`), Xiaomi Pad 6S Pro 12.4 (`sheng`), Huawei MatePad 11 (`dby-w09`), Xiaomi Pad 5 Pro (`elish`), OPPO R11s (`r11s`) |
| **MediaTek `MT6855`** | `mediatek-mt6855-bsp` | `mediatek-mt6855-kernel` | Motorola Moto G54 5G (`cancunf`) |
| **Apple `A9`** | `apple-a9-bsp` | `apple-a9-kernel` | Apple iPhone 6s / 6s Plus (`snowcastle`, Stage 1-2) |

<details>
<summary>Hardware verification notes &amp; XRING O1 open-silicon K/U/F companion repos</summary>

- **Xiaomi 15S Pro (`dijun`)**: Stage 3 hardware adaptation with Day-0 `SELinux Enforcing=1` (`neverallow == 0`) verified on the Linux `6.18` LTS baseline ([Device Docs](https://paeoniaos.com/devices/xiaomi-dijun) | [Hardware Matrix](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp/blob/main/profiles/xiaomi/dijun/HARDWARE.md)).
- **Huawei Qingyun L420x (`qingyun-l420x`)**: Stage 1 CPU/DRM live frames on unmodified stock UOS `5.10.97` + optional `ion_compat.c`; Ethernet SSH/SCP primary and `/dev/sdd7` data storage; native OHOS desktop blocked at `SA10`, GPU/HVGR not started, GPL-3.0 HDI VDI excluded ([Device Docs](https://paeoniaos.com/devices/huawei-qingyun-l420x)).
- **Huawei MatePad Air 2024 (Soft Light Edition) (`bky-w20n`)**: Stage 3 dual-track `Kirin T90` (`hisilicon,charlotte`) adaptation: `Linux 6.18.67-lts` Fix 4-P2 (144Hz/HVGR/touch/stylus/Wi-Fi BT/Audio DSP; `sdd87` fail-closed `NO-GO`, `tmpfs` default), `Linux 5.10.43 #20` (H1-B2 TEEOS / `49fbc428` bridge; camera stage 2 `0x1005 bit 17` pending), and native HarmonyOS 7.0 `SLG .130` V2.5 (`SELinux Enforcing=1`, face unlock, `OmniSU`; 7 `ThermalHdi` `getattr` AVCs pending) ([Device Docs](https://paeoniaos.com/devices/huawei-bky-w20n) | [Device Manifest](https://github.com/PaeoniaOS/devices/tree/main/devices/huawei/bky-w20n) | [Hardware Matrix](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-bsp/blob/main/profiles/huawei/bky-w20n/HARDWARE.md) | [Kernel](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-kernel)).
- **Private incubation tracks**: Qualcomm (`SM8850`, `SM8550`, `SM8250`, `SDM660` + `qualcomm-common`), MediaTek `MT6855`, and Apple `A9` (`S8000` / `S8003`, 16 KiB-page mainline kernel booting OHOS desktop with experimental PowerVR Vulkan) are currently incubating privately.
- **Open-Silicon Companion Repos (`Hi-Jiajun`)**:
  - [`xiaomi-xring-o1-kernel-modules`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-kernel-modules) (`GPL-2.0-only`, K-Track)
  - [`xiaomi-xring-o1-user-drivers`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-user-drivers) (`Apache-2.0` / `MIT`, IPC-isolated `modem-gpl2/`, U-Track)
  - [`xiaomi-xring-o1-firmware`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-firmware) (`Apache-2.0 OR MIT`, zero-blob F-Track)
  - [`xiaomi-dijun-devicetree`](https://github.com/Hi-Jiajun/xiaomi-dijun-devicetree) (`GPL-2.0-only` + `MIT` tools, pure-text DeviceTree)
  - [`mt6639-wifi7-dijun`](https://github.com/Hi-Jiajun/mt6639-wifi7-dijun) (`GPL-3.0`, cross-device `MT6639` Wi-Fi 7 / LE Audio research)

</details>

## References & Credits

- Vendor kernel sources & upstream docs: [Xiaomi Kernel OpenSource (MiCode)](https://github.com/MiCode/Xiaomi_Kernel_OpenSource), [Huawei Open Source Release Center](https://consumer.huawei.com/en/opensource/), [Linux Kernel](https://www.kernel.org/), [OpenHarmony](https://www.openharmony.cn/), and [Android GKI](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image)
- Community bring-up references: [`edk2-msm` (Renegade Project)](https://github.com/edk2-porting/edk2-msm), [`flyqie/L410-HarmonyOS-Adaptations`](https://github.com/flyqie/L410-HarmonyOS-Adaptations), and [paeoniaos.com/community/references](https://paeoniaos.com/community/references)

## Policies & Community

- **Documentation & Governance**: [Device Portal](https://paeoniaos.com/devices/) | [Team Governance](https://github.com/PaeoniaOS-Devices/.github/blob/main/TEAM-GOVERNANCE.md) | [Compliance Policy](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md) | [Porting Guidelines](https://github.com/PaeoniaOS/.github/blob/main/DEVICE-GUIDELINES.md)
- **Community**: [GitHub Discussions](https://github.com/PaeoniaOS/PaeoniaOS/discussions) | QQ Group `913205784` | [Personal Sponsorship (`@Hi-Jiajun`)](https://github.com/Hi-Jiajun/Hi-Jiajun)
