**English** | [简体中文](TEAM-GOVERNANCE.zh-CN.md)

# PaeoniaOS-Devices Silicon Team Governance

## 1. 2+2 Repository Architecture & Cross-Generation Shared Pool

Every active silicon family and concrete device follows the **2+2 standard layout** in `PaeoniaOS-Devices` (all lowercase `kebab-case`):

| Tier & Pattern | Visibility & License | Purpose |
| :--- | :--- | :--- |
| `<chip-vendor>-<soc>-bsp` | Public or private incubation (`Apache-2.0`) | Shared silicon userland hardware adaptation (`common/`) and shared per-board profiles (`profiles/<brand>/<codename>/`). |
| `<chip-vendor>-<soc>-kernel` | Public or private incubation (`GPL-2.0-only`) | Pure-source Linux kernel patch stack (`patches/`), DeviceTree/ACPI sources (`dts/` or `overlays/`), and out-of-tree kernel module C sources (`modules/`). |
| `<brand>-<codename>-overlay` | Public or private incubation (`Apache-2.0`) | Standard per-device board overlay repository (init/fstab overlays, board scripts, product configs, and `HARDWARE*.md`) paired with every concrete device. |
| `<brand>-<codename>-firmware` | **Permanently `Private`** (no OSS license) | Standard per-device proprietary vendor firmware quarantine repository (`SHA256SUMS`, extraction metadata, BYOF staging). **Never flip to Public.** |
| `<vendor>-common` (e.g., `qualcomm-common`) | Private incubation (`Apache-2.0`) | Cross-generation silicon vendor shared userspace modules (`qrtr-glink`, `audio-spf`, `fastrpc`, `wcn-connectivity`) shared by multiple SoC teams (`team-qualcomm-sm8250`/`sm8550`/`sm8850`). |

Cross-silicon modules shared across multiple chip vendors belong in main-org pools: [`PaeoniaOS/ohos-kernel-drivers`](https://github.com/PaeoniaOS/ohos-kernel-drivers) (`GPL-2.0-only`), [`PaeoniaOS/mesa-ohos`](https://github.com/PaeoniaOS/mesa-ohos) (`MIT`), [`PaeoniaOS/builder`](https://github.com/PaeoniaOS/builder) (`Apache-2.0`), and [`PaeoniaOS/core`](https://github.com/PaeoniaOS/core) (`Apache-2.0`). File a quick [Shared Module Claim / RFC](https://github.com/PaeoniaOS/.github/issues/new?template=shared_module_rfc.yml) before writing cross-silicon modules.

## 2. Transparent Read-Only Access & Scoped Write Permissions

- **Organization-Wide Read Transparency (`@PaeoniaOS-Devices/team-all-porters`)**: Every active device porter is a member of `team-all-porters` (`closed`), which holds **`triage`** (read, fork, issue/PR triage) access across **all private repositories** in `PaeoniaOS-Devices` (including `*-bsp`, `*-kernel`, `*-overlay`, `*-common`, and `*-firmware`) so porters can study sibling platforms without friction.
- **Scoped Write Permissions**: `maintain` write permissions remain scoped strictly to each silicon team (`@PaeoniaOS-Devices/team-<chip-vendor>-<soc>`) and organization Owners (`@Hi-Jiajun`, `@ljlVink`). Cross-generation `<vendor>-common` repositories grant `maintain` to all participating silicon teams for that vendor.
- **Permanent Private Firmware Red Line**: Every `*-firmware` repository stays **permanently `Private`** and must **never** be flipped to Public (`Make Public` is strictly prohibited).

## 3. Dual Integration Workflows Supported in Parallel

`PaeoniaOS-Devices` supports two first-class device integration workflows without forcing a single build layout:

1. **Native OHOS `BUILD.gn` Symlink Workflow**: Map `<chip-vendor>-<soc>-bsp` and `<brand>-<codename>-overlay` directly into the OpenHarmony source tree via assembly symlinks while keeping upstream `BUILD.gn` and `bundle.json` intact.
2. **Track B `BYOF` Overlay Workflow**: Pair pure-text board overlays and declarative manifests with locally extracted stock vendor partitions (`byof_inputs`, zero remote proprietary blobs hosted on GitHub).

## 4. Incubation Lightweight CI & Clean Graduation

1. **Private Incubation (`incubation_mode: true`)**: Private source incubation repositories (`*-bsp`, `*-kernel`, `*-overlay`, `<vendor>-common`) call `PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main` with `with: { incubation_mode: true }`. This keeps hard blocks on plaintext private keys, private domain/paid-ROM leaks, broken symlinks, and non-UTF-8 files while downgrading workstation home paths, missing DCO, image locations, and non-secret binary drafts to non-blocking `::warning::` reminders.
2. **Clean Graduation to Public**: Never click `Make Public` on a private repository whose Git history ever contained proprietary vendor binaries. Graduation requires a **zero-binary clean-history sanitized export**, passing strict public CI (`incubation_mode: false`), enabling `main` branch protection, and registering the device manifest in [`PaeoniaOS/devices`](https://github.com/PaeoniaOS/devices).

## 5. Respect for Author Autonomy & Original Attribution

- **No Unauthorized Third-Party Code Migration**: Organization Owners only initialize clean, compliant empty repository scaffolds. External developers decide if and when to migrate code from their personal repositories or upstream community forks (for example `Qcom-OpenHarmony`), preserving full original Git authorship, commit history, and attribution.
- **Zero-Duplication Contract**: Device repositories must **never** copy shared cross-silicon modules from `PaeoniaOS/core`, `PaeoniaOS/recovery`, `PaeoniaOS/builder`, `PaeoniaOS/gki-sdk`, `PaeoniaOS/ohos-kernel-drivers`, or `PaeoniaOS/mesa-ohos`. Reference them via `device.yaml` compatibility declarations and repository links.

## 6. Onboarding a New Silicon Team or Device

1. Open a **New Device / Silicon Intake** issue in [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github/issues) with Stage 0 or Stage 1 evidence.
2. Organization Owners create any missing 2+2 repositories (`<chip-vendor>-<soc>-{bsp,kernel}` and `<brand>-<codename>-{overlay,firmware}`), grant `maintain` to `@PaeoniaOS-Devices/team-<chip-vendor>-<soc>`, and bind `@PaeoniaOS-Devices/team-all-porters` (`triage`) on all private repositories.
3. Track active device status in [`PaeoniaOS/devices/PORTING-MATRIX.md`](https://github.com/PaeoniaOS/devices/blob/main/PORTING-MATRIX.md) and submit validated manifests under `devices/<vendor>/<codename>/` when ready.
