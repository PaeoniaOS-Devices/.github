**English** | [简体中文](README.zh-CN.md)

# PaeoniaOS-Devices/.github

[![CI](https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml/badge.svg)](https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml) [![Latest Release](https://img.shields.io/github/v/release/PaeoniaOS-Devices/.github?include_prereleases&label=Release)](https://github.com/PaeoniaOS-Devices/.github/releases) [![License: MIT](https://img.shields.io/badge/License-MIT-23644C)](LICENSE) [![Docs Portal](https://img.shields.io/badge/Docs-PaeoniaOS_Portal-D62846)](https://paeoniaos.com/devices/)

> **Official Documentation**: [Supported Devices & Silicon Porting Portal — PaeoniaOS Docs](https://paeoniaos.com/devices/)  
> **Project Scope & Compliance**: **Bringing HarmonyOS to more devices.** PaeoniaOS is **not a standalone operating system**; it is an open-source project porting HarmonyOS & OpenHarmony to non-native hardware (BSP, verification, recovery, and tooling). Currently under active development with zero proprietary firmware or prebuilt commercial images hosted; see [`LEGAL.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md).

---

## 1. Governance & Template Contents

| File / Path | Scope |
| :--- | :--- |
| [`profile/README.md`](profile/README.md) ([Chinese](profile/README.zh-CN.md)) | `PaeoniaOS-Devices` organization frontpage and active silicon table. |
| [`TEAM-GOVERNANCE.md`](TEAM-GOVERNANCE.md) ([Chinese](TEAM-GOVERNANCE.zh-CN.md)) | Naming convention, team onboarding, and zero-duplication contract. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) ([Chinese](CONTRIBUTING.zh-CN.md)) | Contribution and DCO sign-off guide. |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) ([Chinese](CODE_OF_CONDUCT.zh-CN.md)) | Community conduct summary. |
| [`SECURITY.md`](SECURITY.md) ([Chinese](SECURITY.zh-CN.md)) | Vulnerability reporting instructions. |
| [`.github/FUNDING.yml`](.github/FUNDING.yml) | Default organization-wide Sponsor link pointing to maintainer [`@Hi-Jiajun`'s profile README sponsorship section](https://github.com/Hi-Jiajun/Hi-Jiajun). |
| [`.github/CODEOWNERS`](.github/CODEOWNERS) & [`.github/dependabot.yml`](.github/dependabot.yml) | Single-maintainer default code owner review routing (`* @Hi-Jiajun`, zero team-wide email spam; see [`TEAM-GOVERNANCE.md`](TEAM-GOVERNANCE.md)) and weekly GitHub Actions dependency updates. |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) & [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | Default issue and PR templates across `PaeoniaOS-Devices`. |
| [`.github/workflows/hygiene-selfcheck.yml`](.github/workflows/hygiene-selfcheck.yml), [`pr-assistant.yml`](.github/workflows/pr-assistant.yml) & [`stale.yml`](.github/workflows/stale.yml) | Automated zero-blob hygiene gate, zero-checkout PR triage assistant, and 60-day stale lifecycle caller. |

---

## 2. Silicon Porting Rules & License Isolation

- **Paired Silicon Repositories**: `<vendor>-<soc>-bsp` (`Apache-2.0` userspace hardware adaptation) and `<vendor>-<soc>-kernel` (`GPL-2.0-only` pure-source kernel/DeviceTree).
- **Zero-Duplication Contract**: Device repositories must never copy shared runtime components from [`PaeoniaOS/core`](https://github.com/PaeoniaOS/core), [`PaeoniaOS/recovery`](https://github.com/PaeoniaOS/recovery), [`PaeoniaOS/builder`](https://github.com/PaeoniaOS/builder), or [`PaeoniaOS/gki-sdk`](https://github.com/PaeoniaOS/gki-sdk).

---

## 3. Quick Start (Silicon Repo Onboarding)

```yaml
# Enable shared dual-org hygiene gate inside a new silicon repo .github/workflows/ci.yml
jobs:
  hygiene:
    uses: PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main
```

```bash
# Sign off commits under DCO 1.1 before submitting a silicon PR
git commit -s -m "feat(bsp): add board profile"
```

---

## 4. Upstream & Downstream Ecosystem

- **Official Devices Docs**: [Supported Devices Portal](https://paeoniaos.com/devices/) and [Xiaomi 15S Pro (`dijun`)](https://paeoniaos.com/devices/xiaomi-dijun)
- **Dual-Org Governance & Registry**: [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github) and [`PaeoniaOS/devices`](https://github.com/PaeoniaOS/devices)
- **Active XRING O1 Repositories**: [`PaeoniaOS-Devices/xiaomi-xring-o1-bsp`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp) and [`PaeoniaOS-Devices/xiaomi-xring-o1-kernel`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-kernel)

---

## 5. License & Compliance

- Governance templates and community health files are licensed under the [MIT License](LICENSE).
- **Compliance & Contributing**: Source and configuration only (zero proprietary binaries); commits require DCO 1.1 sign-off (`git commit -s`). See [`LEGAL.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md) and [`CONTRIBUTING.md`](https://github.com/PaeoniaOS/.github/blob/main/CONTRIBUTING.md).
- **Non-Affiliation**: PaeoniaOS is not a standalone operating system; it is an independent open-source project porting HarmonyOS & OpenHarmony to non-native hardware, not affiliated with any silicon or device vendor; brand names are used solely for hardware compatibility identification.
