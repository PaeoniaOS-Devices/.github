**English** | [简体中文](README.zh-CN.md)

<p align="center">
  <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/paeonia-icon.svg" width="68" height="68" alt="PaeoniaOS Emblem" />
</p>

<h1 align="center">PaeoniaOS-Devices/.github</h1>

<p align="center">
  Organization profile, 2+2 silicon team governance, and default templates for PaeoniaOS-Devices
</p>

<p align="center">
  <a href="https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml"><img alt="CI" src="https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml/badge.svg" /></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-23644C" /></a>
  <a href="https://paeoniaos.com/devices/"><img alt="Docs" src="https://img.shields.io/badge/Docs-paeoniaos.com-D62846" /></a>
</p>

<p align="center">
  <a href="profile/README.md">Org Profile</a> |
  <a href="TEAM-GOVERNANCE.md">Team Governance</a> |
  <a href="https://paeoniaos.com/devices/">Device Portal</a> |
  <a href="https://github.com/PaeoniaOS/.github">PaeoniaOS/.github</a>
</p>

> [!NOTE]
> **Bringing HarmonyOS to more devices.** PaeoniaOS is **not a standalone operating system** or distribution. All public repositories host source code and documentation only (zero proprietary firmware or commercial images). See [`PaeoniaOS/.github/LEGAL.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md).

## `2+2` Porting Layout

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-light.svg" />
    <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-light.svg" alt="PaeoniaOS 2+2 Porting Architecture and Workspace Workflow" width="100%" />
  </picture>
</p>

## Repository Contents

| Path | Role |
| :--- | :--- |
| [`profile/README.md`](profile/README.md) ([简体中文](profile/README.zh-CN.md)) | Public organization frontpage and active chipset summary. |
| [`TEAM-GOVERNANCE.md`](TEAM-GOVERNANCE.md) ([简体中文](TEAM-GOVERNANCE.zh-CN.md)) | `2+2` repository naming, permissions, visibility fuse, and onboarding rules. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) ([简体中文](CONTRIBUTING.zh-CN.md)) | DCO 1.1 commit sign-off and PR guidelines. |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) & [`SECURITY.md`](SECURITY.md) | Community conduct and private vulnerability reporting paths. |
| [`.github/`](.github/) | Issue/PR templates, single-maintainer `CODEOWNERS`, Dependabot, and shared CI callers. |

## Silicon Onboarding Quickstart

```yaml
# Call the shared hygiene and visibility-fuse gate in .github/workflows/ci.yml
jobs:
  hygiene:
    uses: PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main
```

```bash
# Sign every commit with DCO 1.1 before opening a PR
git commit -s -m "feat(bsp): add board profile"
```

> **CI Scope**: Public CI runs the shared `reusable-hygiene-gate.yml` (visibility fuse, zero-blob, secret/URL hygiene, DCO 1.1). It does **not** verify GitHub team ACLs, private incubation repos, or BSP/kernel builds.

> [!TIP]
> Device repositories never duplicate shared code from `PaeoniaOS/core`, `PaeoniaOS/recovery`, `PaeoniaOS/builder`, `PaeoniaOS/gki-sdk`, or the RFC shared-pool scaffolds `PaeoniaOS/ohos-kernel-drivers` and `PaeoniaOS/mesa-ohos`.

## References & Credits

- Upstream standards & platforms: [OpenHarmony](https://www.openharmony.cn/), [Linux Kernel](https://www.kernel.org/), [SPDX License List](https://spdx.org/licenses/), and [DCO 1.1](https://developercertificate.org/)
- Complete 52-link upstream catalog: [paeoniaos.com/community/references](https://paeoniaos.com/community/references)

## Links & License

- Docs & companion repos: [Device Portal](https://paeoniaos.com/devices/) | [`PaeoniaOS/PaeoniaOS`](https://github.com/PaeoniaOS/PaeoniaOS) | [`PaeoniaOS/devices`](https://github.com/PaeoniaOS/devices) | [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github)
- License: [MIT](LICENSE). Independent open-source project, unaffiliated with any silicon or device vendor.
