**English** | [简体中文](https://github.com/PaeoniaOS-Devices/.github/blob/main/profile/README.zh-CN.md)

<p align="center">
  <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/logo.svg" width="72" height="72" alt="PaeoniaOS Emblem" />
</p>

<h1 align="center">PaeoniaOS-Devices</h1>

<p align="center">
  <strong>Bringing HarmonyOS to more devices — device BSPs and kernels for HarmonyOS &amp; OpenHarmony porting (<a href="https://github.com/PaeoniaOS">PaeoniaOS</a>, not a standalone OS)</strong>
</p>

<p align="center">
  <a href="https://paeoniaos.com/devices/">Supported Devices Portal</a> |
  <a href="https://paeoniaos.com/devices/xiaomi-dijun">Xiaomi 15S Pro (dijun) Docs</a> |
  <a href="https://github.com/PaeoniaOS/devices">Device Registry</a> |
  <a href="https://github.com/PaeoniaOS/.github/blob/main/DEVICE-GUIDELINES.md">Porting Guidelines</a>
</p>

> **Project Scope & Compliance**: **Bringing HarmonyOS to more devices.** PaeoniaOS is **not a standalone operating system**; it is an open-source project porting HarmonyOS & OpenHarmony to non-native hardware (BSP, verification, recovery, and tooling). Currently under active development with zero proprietary firmware or prebuilt commercial images hosted; see [`LEGAL.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md).

---

## 1. About `PaeoniaOS-Devices`

- **Separation from Porting Core & Cross-Silicon Pools**: Cross-silicon repositories ([`PaeoniaOS/core`](https://github.com/PaeoniaOS/core), [`PaeoniaOS/ohos-kernel-drivers`](https://github.com/PaeoniaOS/ohos-kernel-drivers), [`PaeoniaOS/mesa-ohos`](https://github.com/PaeoniaOS/mesa-ohos), [`PaeoniaOS/recovery`](https://github.com/PaeoniaOS/recovery), [`PaeoniaOS/builder`](https://github.com/PaeoniaOS/builder), [`PaeoniaOS/gki-sdk`](https://github.com/PaeoniaOS/gki-sdk), [`PaeoniaOS/devices`](https://github.com/PaeoniaOS/devices), [`PaeoniaOS/plugin`](https://github.com/PaeoniaOS/plugin), [`PaeoniaOS/docs`](https://github.com/PaeoniaOS/docs)) live in [`PaeoniaOS`](https://github.com/PaeoniaOS); silicon- and device-specific repositories live here.
- **2+2 Repository Architecture & `<vendor>-common`**: Each silicon family uses paired repositories (`<chip-vendor>-<soc>-bsp` under `Apache-2.0` + `<chip-vendor>-<soc>-kernel` under `GPL-2.0-only`), while each concrete device gets paired `<brand>-<codename>-overlay` (`Apache-2.0`) and permanently private `<brand>-<codename>-firmware` (never flipped to Public). Cross-generation vendor modules live in `<vendor>-common` (such as `qualcomm-common`).
- **Transparent Read Access, Scoped Write Permissions & Single-Maintainer `CODEOWNERS`**: `@PaeoniaOS-Devices/team-all-porters` grants `triage` read-only visibility across all **47/47 active private repositories** in `PaeoniaOS-Devices`, while write (`maintain`) permissions stay scoped to each `team-<chip-vendor>-<soc>`. Automatic `.github/CODEOWNERS` routing uses single-maintainer assignment (plus per-device subdirectory rules on multi-device shared-SoC repos, never `@PaeoniaOS-Devices/team-*`) so teams retain `maintain` permissions for manual `@` reviews without team-wide email spam.
- **Dual Integration Workflows & Incubation CI**: Both the **Native OHOS `BUILD.gn` Symlink Workflow** and **Track B `BYOF` Overlay Workflow** are first-class citizens. Private incubation repos run `reusable-hygiene-gate.yml@main` with `incubation_mode: true` and must pass a zero-binary clean-history export before public graduation.
- **Author Autonomy**: Scaffolds stay clean and empty until each maintainer chooses to migrate their own code with full original authorship and attribution.

---

## 2. Active Silicon Families

See the full 9-chipset, 13-device porting roster in [`PaeoniaOS/devices/PORTING-MATRIX.md`](https://github.com/PaeoniaOS/devices/blob/main/PORTING-MATRIX.md) (including private-incubation Qualcomm `SDM660`/`SM8250`/`SM8550`/`SM8850` + `qualcomm-common`, MediaTek `MT6855`, and Apple `A9` tracks).

| Silicon Family | Userspace BSP (`Apache-2.0`) | Kernel & DeviceTree (`GPL-2.0-only`) | Active Public & Incubating Devices |
| :--- | :--- | :--- | :--- |
| **Xiaomi `XRING O1`** | [`xiaomi-xring-o1-bsp`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp) | [`xiaomi-xring-o1-kernel`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-kernel) | Xiaomi 15S Pro (`dijun`, Stage 3, Day-0 `SELinux Enforcing=1` Verified, [Hardware Matrix](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp/blob/main/profiles/xiaomi/dijun/HARDWARE.md), [Device Docs](https://paeoniaos.com/devices/xiaomi-dijun)); Xiaomi Pad 7 Ultra (`jinghu`, private incubation); Xiaomi Pad 7S Pro 12.5 (`violin`, `@ChaYeWuu`, private incubation) |
| **HiSilicon `Charlotte` (`Kirin 9000S / 9000C / T90`)** | [`hisilicon-charlotte-bsp`](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-bsp) | [`hisilicon-charlotte-kernel`](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-kernel) | Huawei Qingyun L420x (`qingyun-l420x`, Stage 1: stock UOS `5.10.97-arm64-desktop-full` unmodified + empty patch series + optional `ion_compat.c`, CPU/DRM live frames, SSH/SCP primary, `/dev/sdd7` data; native OHOS desktop blocked at `SA10`, `GPU/HVGR: Not started`, GPL-3.0 HDI VDI excluded, [Hardware Matrix](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-bsp/blob/main/profiles/huawei/qingyun-l420x/HARDWARE.md), [Device Docs](https://paeoniaos.com/devices/huawei-qingyun-l420x)); Huawei MatePad Air 2024 (Soft Light Edition) (`bky-w20n`, private incubation) |
| **Qualcomm `SM8850` / `SM8550` / `SM8250` / `SDM660`** | `qualcomm-{sm8850,sm8550,sm8250,sdm660}-bsp` + `qualcomm-common` *(private incubation)* | `qualcomm-{sm8850,sm8550,sm8250,sdm660}-kernel` *(private incubation)* | OnePlus Pad 3 Pro (`opd2513`), Honor WIN (`aap-an00`), Xiaomi Pad 6S Pro 12.4 (`sheng`), Huawei MatePad 11 (`dby-w09`), Xiaomi Pad 5 Pro (`elish`), OPPO R11s (`r11s`, `team-qualcomm-sdm660`) |
| **MediaTek `MT6855`** | `mediatek-mt6855-bsp` *(private incubation)* | `mediatek-mt6855-kernel` *(private incubation)* | Motorola Moto G54 5G (`cancunf`, `team-mediatek-mt6855`) |
| **Apple `A9` (`S8000 / S8003`)** | `apple-a9-bsp` *(private incubation)* | `apple-a9-kernel` *(private incubation)* | Apple iPhone 6s / 6s Plus (`snowcastle`, `team-apple-a9`, boots OHOS 7.0 desktop & experimental PowerVR acceleration) |

> **Hardware Verification Baseline**: Xiaomi 15S Pro (`dijun`) Stage 3 adaptation is **Day-0 SELinux Enforcing=1 Verified** (`neverallow == 0`). See [Supported Devices Docs](https://paeoniaos.com/devices/) and [Xiaomi 15S Pro Guide](https://paeoniaos.com/devices/xiaomi-dijun).

---

## 3. Open-Source Silicon Companion Track (`XRING O1`)

Independent, zero-OEM-binary open-source kernel, userspace driver, firmware tooling (`v0.1.0` across K/U/F tracks), and pure-source DeviceTree (`v0.2.0`) repositories maintained by `@Hi-Jiajun` alongside the dual-organization tree:

| Repository | License | Scope |
| :--- | :--- | :--- |
| [`Hi-Jiajun/xiaomi-xring-o1-kernel-modules`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-kernel-modules) | `GPL-2.0-only` | Independent Linux 6.18 kernel modules, zero-KMI-drift `6.18.32-4k` / `6.18.67-4k` LTS patches, sibling recovered modules, and KUnit / L1-L3 verification gates for `XRING O1` (`v0.1.0`). |
| [`Hi-Jiajun/xiaomi-xring-o1-user-drivers`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-user-drivers) | `Apache-2.0` / `Apache-2.0 OR MIT` (`modem-gpl2/` isolated `GPL-2.0-only`) | OS-neutral userspace drivers (`open-batterysecret`, `vpu-stateless`, `npu-nnrt`, `npu-timvx-aot`, `camera-cdi`, and IPC-isolated `modem-gpl2` daemons; `v0.1.0`). |
| [`Hi-Jiajun/xiaomi-xring-o1-firmware`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-firmware) | `Apache-2.0 OR MIT` | OS-neutral firmware tooling, safety validators, and coprocessor scripts (`cirrus-csdsp`, `vdsp-xrp`, `isp-overlay`; zero proprietary blobs; `v0.1.0`). |
| [`Hi-Jiajun/xiaomi-dijun-devicetree`](https://github.com/Hi-Jiajun/xiaomi-dijun-devicetree) | `GPL-2.0-only` (`MIT` tools) | Pure-source Linux DeviceTree (`base.dts` + 8 `dtbo/*.dts`), `dt-bindings/xring/`, KMI `.symvers`, and custom kernel stack across HyperOS 2/3/4 (`v0.2.0`). |

---

## 4. Policies & Community

- [Official Devices Portal (`docs/devices/`)](https://paeoniaos.com/devices/) | [Open-Source Compliance Policy](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md) | [Device Porting Guidelines](https://github.com/PaeoniaOS/.github/blob/main/DEVICE-GUIDELINES.md)
- [Team Onboarding & Governance](https://github.com/PaeoniaOS-Devices/.github/blob/main/TEAM-GOVERNANCE.md) | [Device Registry (`PaeoniaOS/devices`)](https://github.com/PaeoniaOS/devices)
- **Community**: [GitHub Discussions](https://github.com/PaeoniaOS/.github/discussions) | QQ Group `913205784` | [Sponsorship (`@Hi-Jiajun`, README dropdown)](https://github.com/Hi-Jiajun/Hi-Jiajun)
