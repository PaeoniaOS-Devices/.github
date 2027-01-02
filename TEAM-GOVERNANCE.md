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
| `<vendor>-common` (e.g., `qualcomm-common`) | Private incubation (`Apache-2.0`) | Cross-generation silicon vendor shared userspace modules (`qrtr-glink`, `audio-spf`, `fastrpc`, `wcn-connectivity`) shared by multiple SoC teams (`team-qualcomm-sdm660`/`sm8250`/`sm8550`/`sm8750`/`sm8850`). |

### Active Silicon Teams & Current Roster

`PaeoniaOS-Devices` coordinates per-chipset silicon maintainer teams across all confirmed targets (live chipset/device counts, full `2+2` links, and per-device stages are tracked authoritatively in [`PaeoniaOS/devices/catalog/devices.json`](https://github.com/PaeoniaOS/devices/blob/main/catalog/devices.json) and generated [`PORTING-MATRIX.md`](https://github.com/PaeoniaOS/devices/blob/main/PORTING-MATRIX.md)):

- `team-xiaomi-xring-o1`: Xiaomi `XRING O1` (`dijun`, `jinghu`, and Xiaomi Pad 7S Pro 12.5 `violin` maintained by `@ChaYeWuu`)
- `team-hisilicon-charlotte`: HiSilicon `Kirin 9000C` (`qingyun-l420x`)
- `team-qualcomm-sm8850`: Qualcomm `SM8850` (`opd2513`, `aap-an00`, plus `qualcomm-common`)
- `team-qualcomm-sm8750`: Qualcomm `SM8750` (Snapdragon 8 Elite, Xiaomi 15 `dada`, plus `qualcomm-common`)
- `team-qualcomm-sm8550`: Qualcomm `SM8550` (`sheng`, plus `qualcomm-common`)
- `team-qualcomm-sm8250`: Qualcomm `SM8250` / `SM8250-AC` (`dby-w09`, `elish`, plus `qualcomm-common`)
- `team-qualcomm-sdm660`: Qualcomm `SDM660` (`r11s`, plus `qualcomm-common`)
- `team-mediatek-mt6891`: MediaTek `MT6891` (Dimensity 1100, Redmi Note 10 Pro 5G `chopin`)
- `team-mediatek-mt6855`: MediaTek `MT6855` (`cancunf`)
- `team-mediatek-mt5895`: MediaTek `MT5895` (Xiaomi Mi TV Master 77 OLED `tschick`, Stage 0)
- `team-apple-a9`: Apple `A9` (`S8000` / `S8003`, unified `snowcastle` for iPhone 6s / 6s Plus)

Cross-silicon modules shared across multiple chip vendors belong in main-org pools: [`PaeoniaOS/ohos-kernel-drivers`](https://github.com/PaeoniaOS/ohos-kernel-drivers) (`GPL-2.0-only`), [`PaeoniaOS/mesa-ohos`](https://github.com/PaeoniaOS/mesa-ohos) (`MIT`), [`PaeoniaOS/builder`](https://github.com/PaeoniaOS/builder) (`Apache-2.0`), and [`PaeoniaOS/core`](https://github.com/PaeoniaOS/core) (`Apache-2.0`). File a quick [Shared Module Claim / RFC](https://github.com/PaeoniaOS/.github/issues/new?template=shared_module_rfc.yml) before writing cross-silicon modules.

## 2. Four Repository Naming Classes & Frictionless Private Development Standard

PaeoniaOS keeps the three-organization structure (`PaeoniaOS`, `PaeoniaOS-Devices`, and `KiLiminal-Lab`) without adding a fourth organization. Public/private boundaries are defined by repository suffix and enforced automatically by the CI visibility fuse in [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github/blob/main/.github/workflows/reusable-hygiene-gate.yml):

1. **`<brand>-<codename>-firmware` (Permanent `Private` Firmware Quarantine)**: Strictly `Private` closed-source extracted firmware staging with no open-source `LICENSE`, hard-locked by the CI visibility fuse against accidental public exposure. If a team needs to publish pure open-source, zero-binary firmware parsing or validation toolchains, name that repository `*-fw-tools` and never occupy the `-firmware` suffix.
2. **`<vendor>-<soc>-{bsp,kernel}`, `<brand>-<codename>-overlay`, and `<vendor>-common` (Standard Incubation Source Repositories)**: Keep `Private` with `incubation_mode: true` throughout development. Zero `Public` constraints apply during incubation: work directly inside the private repository using Git branches and local `git worktree` for parallel development instead of creating redundant `-dev` repositories. Once mature at Stage 3, export only a sanitized, zero-binary clean-history snapshot to `Public` and switch to `incubation_mode: false`.
3. **`*-dev` and `*-private` Suffixes (On-Demand Permanent `Private` Debug Companions)**: Permanently `Private` and hard-locked by the CI visibility fuse against accidental publication. Open a `*-dev` repository **only** when a standard-named repository is already `Public` and the team needs multiple contributors to push non-public, unsanitized, or reverse-engineering debug code remotely (because every branch inside a GitHub `Public` repository is publicly visible to everyone).
4. **`*-fw-tools` (Public Open-Source Zero-Binary Firmware Toolchains)**: Dedicated public repository naming for pure open-source, zero-binary firmware parsers, validators, and BYOF helper scripts (`Apache-2.0` or `MIT`), keeping public tooling cleanly separated from permanently private `*-firmware` quarantine repositories.

## 3. Transparent Read-Only Access & Scoped Write Permissions

- **Organization-Wide Read Transparency (`PaeoniaOS-Devices/team-all-porters`)**: Every active device porter is a member of `team-all-porters` (`closed`), which holds **`triage`** (read, fork, issue/PR triage) access across **all active private repositories** in `PaeoniaOS-Devices` (including `*-bsp`, `*-kernel`, `*-overlay`, `*-common`, `*-dev`, and `*-firmware`) so porters can study sibling platforms without friction.
- **Scoped Write Permissions**: `maintain` write permissions remain scoped strictly to each silicon team (`@PaeoniaOS-Devices/team-<chip-vendor>-<soc>`) and organization Owners (`@Hi-Jiajun`, `@ljlVink`). Cross-generation `<vendor>-common` repositories grant `maintain` to all participating silicon teams for that vendor.
- **Single-Maintainer `CODEOWNERS` Routing (Anti-Email-Spam Policy)**: Across all repositories in `PaeoniaOS-Devices`, `.github/CODEOWNERS` routes automatic PR reviews strictly to single maintainers rather than `@PaeoniaOS-Devices/team-*` handles. Single-device `*-overlay`/`*-firmware` repos and single-owner SoC `*-bsp`/`*-kernel` repos assign `* @<Owner>`; multi-device shared-SoC `*-bsp`/`*-kernel` repos default to `* @Hi-Jiajun` with per-device path rules (`/profiles/<brand>/<codename>/`, `/dts/<brand>/<codename>/`, `/overlays/<codename>*`) routed to each device maintainer; cross-generation `<vendor>-common` defaults to `* @Hi-Jiajun`. Silicon teams retain full `maintain` permissions and can be manually `@`-mentioned whenever peer review is needed.
- **Permanent Private Suffix Red Line**: Every `*-firmware`, `*-dev`, and `*-private` repository stays **permanently `Private`** and must **never** be flipped to Public (`Make Public` is strictly prohibited and blocked by CI).

## 4. Dual Integration Workflows Supported in Parallel

`PaeoniaOS-Devices` supports two first-class device integration workflows without forcing a single build layout:

1. **Native OHOS `BUILD.gn` Symlink Workflow**: Map `<chip-vendor>-<soc>-bsp` and `<brand>-<codename>-overlay` directly into the OpenHarmony source tree via assembly symlinks while keeping upstream `BUILD.gn` and `bundle.json` intact.
2. **Route B (Local BYOF) Overlay Workflow**: Pair pure-text board overlays and declarative manifests with locally extracted stock vendor partitions (`byof_inputs`, zero remote proprietary blobs hosted on GitHub).

## 5. Incubation Lightweight CI, Visibility Fuse & Clean Graduation

1. **Private-Only Visibility & Incubation Fuse (Hard Lock)**: The first step of `PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main` automatically fails (`exit 1`) if any `Public` repository carries a permanent-private suffix (`-firmware`, `-dev`, or `-private`, case-insensitive) or still enables `incubation_mode: true`.
2. **Private Incubation (`incubation_mode: true`)**: Private source incubation repositories (`*-bsp`, `*-kernel`, `*-overlay`, `<vendor>-common`) call `PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main` with `with: { incubation_mode: true }`. This keeps hard blocks on plaintext private keys, private domain/paid-ROM leaks, broken symlinks, and non-UTF-8 files while downgrading workstation home paths, missing DCO, image locations, and non-secret binary drafts to non-blocking `::warning::` reminders.
3. **Clean Graduation to Public**: Never click `Make Public` on a private repository whose Git history ever contained proprietary vendor binaries. Graduation requires a **zero-binary clean-history sanitized export**, passing strict public CI (`incubation_mode: false`), enabling `main` branch protection, and registering the device manifest in [`PaeoniaOS/devices`](https://github.com/PaeoniaOS/devices).

## 6. Respect for Author Autonomy & Original Attribution

- **No Unauthorized Third-Party Code Migration**: Organization Owners only initialize clean, compliant empty repository scaffolds. External developers decide if and when to migrate code from their personal repositories or upstream community forks (for example `Qcom-OpenHarmony`), preserving full original Git authorship, commit history, and attribution.
- **Zero-Duplication Contract**: Device repositories must **never** copy shared cross-silicon modules from `PaeoniaOS/core`, `PaeoniaOS/recovery`, `PaeoniaOS/builder`, `PaeoniaOS/gki-sdk`, `PaeoniaOS/ohos-kernel-drivers`, or `PaeoniaOS/mesa-ohos`. Reference them via `device.yaml` compatibility declarations and repository links.

## 7. Onboarding a New Silicon Team or Device

1. Open a **New Device / Silicon Intake** issue in [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github/issues) with Stage 0 or Stage 1 evidence.
2. Organization Owners create any missing 2+2 repositories (`<chip-vendor>-<soc>-{bsp,kernel}` and `<brand>-<codename>-{overlay,firmware}`), grant `maintain` to `PaeoniaOS-Devices/team-<chip-vendor>-<soc>`, bind `PaeoniaOS-Devices/team-all-porters` (`triage`) on all private repositories, and configure single-maintainer `.github/CODEOWNERS` routing (sole owner for single-device/single-owner repos, or `* @Hi-Jiajun` plus per-device subdirectory rules on multi-device shared-SoC repos; never org-team handles such as `PaeoniaOS-Devices/team-*`).
3. Track active device status in [`PaeoniaOS/devices/PORTING-MATRIX.md`](https://github.com/PaeoniaOS/devices/blob/main/PORTING-MATRIX.md) and submit validated manifests under `devices/<vendor>/<codename>/` when ready.
