**English** | [简体中文](TEAM-GOVERNANCE.zh-CN.md)

# PaeoniaOS-Devices Silicon Team Governance

## 1. Repository Naming Standard

| Pattern | License | Purpose |
| :--- | :--- | :--- |
| `<vendor>-<soc>-bsp` | `Apache-2.0` | Shared silicon userland hardware adaptation (`common/`) + per-board `profiles/<vendor>/<codename>/`. |
| `<vendor>-<soc>-kernel` | `GPL-2.0-only` | Pure-source kernel patch stack (`patches/`), DeviceTree/ACPI overlays (`dts/` or `overlays/`), and out-of-tree kernel module C sources (`modules/` or `kmod/`). |
| `<vendor>-<codename>-overlay` *(optional)* | `Apache-2.0` | Optional board-only overlay repository when an independent maintainer adopts a sibling device on an existing SoC. |

## 2. Onboarding a New Silicon Team

1. Open a **New Device / Silicon Intake** issue in [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github/issues) with Stage 0 or Stage 1 evidence.
2. Core maintainers create `<vendor>-<soc>-bsp` and `<vendor>-<soc>-kernel` inside `PaeoniaOS-Devices` and grant `Maintain` access strictly to `@PaeoniaOS-Devices/team-<vendor>-<soc>`.
3. Enable `PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main` and `main` branch protection before accepting PRs.
4. Register device manifests under [`PaeoniaOS/devices/devices/<vendor>/<codename>/`](https://github.com/PaeoniaOS/devices).

## 3. Zero-Duplication Contract

Device repositories must **never** copy shared cross-silicon modules from `PaeoniaOS/core`, `PaeoniaOS/recovery`, `PaeoniaOS/builder`, `PaeoniaOS/gki-sdk`, or `PaeoniaOS/uniodeck`. Reference them via version compatibility in `device.yaml` and repository documentation.
