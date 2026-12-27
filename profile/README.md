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

- **Separation from Porting Core & Tooling**: Cross-silicon repositories ([`PaeoniaOS/core`](https://github.com/PaeoniaOS/core), [`PaeoniaOS/recovery`](https://github.com/PaeoniaOS/recovery), [`PaeoniaOS/builder`](https://github.com/PaeoniaOS/builder), [`PaeoniaOS/gki-sdk`](https://github.com/PaeoniaOS/gki-sdk), [`PaeoniaOS/devices`](https://github.com/PaeoniaOS/devices), [`PaeoniaOS/plugin`](https://github.com/PaeoniaOS/plugin), [`PaeoniaOS/docs`](https://github.com/PaeoniaOS/docs)) live in [`PaeoniaOS`](https://github.com/PaeoniaOS); silicon- and device-specific adaptation repositories live here.
- **Per-Silicon Teams & License Domains**: Each silicon family receives paired repositories (`<vendor>-<soc>-bsp` under `Apache-2.0` and `<vendor>-<soc>-kernel` under `GPL-2.0-only`) with dedicated team permissions.
- **Multi-Device Layout per SoC**: Sibling devices sharing one SoC share one `bsp` (isolating board deltas under `profiles/<vendor>/<codename>/`) and one `kernel` repository on `main`, without divergent per-device Git branches. Each device registers its manifest in [`PaeoniaOS/devices`](https://github.com/PaeoniaOS/devices); optional external maintainers may also use `<vendor>-<codename>-overlay` via `soc.device_overlay_repo`.

---

## 2. Active Silicon Families

| Silicon Family | Userspace BSP (`Apache-2.0`) | Kernel & DeviceTree (`GPL-2.0-only`) | Active Devices |
| :--- | :--- | :--- | :--- |
| **Xiaomi `XRING O1`** | [`xiaomi-xring-o1-bsp`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp) | [`xiaomi-xring-o1-kernel`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-kernel) | Xiaomi 15S Pro (`dijun`, Stage 3, Day-0 `SELinux Enforcing=1` Verified, [Hardware Matrix](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp/blob/main/profiles/xiaomi/dijun/HARDWARE.md), [Device Docs](https://paeoniaos.com/devices/xiaomi-dijun)) |
| **HiSilicon `Kirin 9000C`** | [`hisilicon-charlotte-bsp`](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-bsp) | [`hisilicon-charlotte-kernel`](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-kernel) | Huawei Qingyun L420x (`qingyun-l420x`, Stage 1: stock UOS `5.10.97-arm64-desktop-full` unmodified + empty patch series + optional `ion_compat.c`, CPU/DRM live frames, SSH/SCP primary, `/dev/sdd7` data; native OHOS desktop blocked at `SA10`, `GPU/HVGR: Not started`, GPL-3.0 HDI VDI excluded, [Hardware Matrix](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-bsp/blob/main/profiles/huawei/qingyun-l420x/HARDWARE.md), [Device Docs](https://paeoniaos.com/devices/huawei-qingyun-l420x)) |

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
