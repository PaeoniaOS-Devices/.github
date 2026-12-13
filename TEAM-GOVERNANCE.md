**English** | [简体中文](TEAM-GOVERNANCE.zh-CN.md)

# UniOHOS-Devices Silicon Team Governance

## 1. Repository Naming Standard

| Pattern | License | Purpose |
| :--- | :--- | :--- |
| `<vendor>-<soc>-bsp` | `Apache-2.0` | Shared silicon userland hardware adaptation (`common/`) + per-board `profiles/<vendor>/<codename>/`. |
| `<vendor>-<soc>-kernel` | `GPL-2.0-only` | Pure-source kernel patch stack (`patches/`), DeviceTree/ACPI overlays (`dts/` or `overlays/`), and out-of-tree kernel module C sources (`modules/` or `kmod/`). |
| `<vendor>-<codename>-overlay` *(optional)* | `Apache-2.0` | Optional board-only overlay repository when an independent maintainer adopts a sibling device on an existing SoC. |

## 2. Onboarding a New Silicon Team

1. Open a **New Device / Silicon Intake** issue in [`UniOHOS/.github`](https://github.com/UniOHOS/.github/issues) with Stage 0 or Stage 1 evidence.
2. Core maintainers create `<vendor>-<soc>-bsp` and `<vendor>-<soc>-kernel` inside `UniOHOS-Devices` and grant `Maintain` access strictly to `@UniOHOS-Devices/team-<vendor>-<soc>`.
3. Enable `UniOHOS/.github/.github/workflows/reusable-hygiene-gate.yml@main` and `main` branch protection before accepting PRs.
4. Register device manifests under [`UniOHOS/devices/devices/<vendor>/<codename>/`](https://github.com/UniOHOS/devices).

## 3. Zero-Duplication Contract

Device repositories must **never** copy shared cross-silicon modules from `UniOHOS/core`, `UniOHOS/recovery`, `UniOHOS/builder`, `UniOHOS/gki-sdk`, or `UniOHOS/uniodeck`. Reference them via version compatibility in `device.yaml` and repository documentation.
