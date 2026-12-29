**English** | [简体中文](CONTRIBUTING.zh-CN.md)

# Contributing to PaeoniaOS-Devices

All repositories under `PaeoniaOS-Devices` follow the contribution and compliance rules in [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github):

1. **DCO 1.1 Sign-Off Required**: Sign off every commit (`git commit -s`) with a valid `Signed-off-by: Name <email>` trailer.
2. **SPDX License Headers**: Include `SPDX-License-Identifier: Apache-2.0` (`*-bsp` / `*-overlay`) or `GPL-2.0-only` (`*-kernel`) at the top of new source files.
3. **Zero Proprietary Binaries & Zero PII**: Never commit compiled `.so`, `.ko`, `.img`, `.dtb`, `.dtbo`, `.aml`, `.ta`, or firmware blobs, and mask device serial numbers, IMEIs, MAC addresses, and personal workstation paths.
4. **Full Guidelines**: See [`PaeoniaOS/.github/CONTRIBUTING.md`](https://github.com/PaeoniaOS/.github/blob/main/CONTRIBUTING.md), [`LEGAL.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.md), and [`TEAM-GOVERNANCE.md`](TEAM-GOVERNANCE.md).

## Documentation & Cross-Repo Sync on Push / PR (6-Point Device Checklist)

Pushing code or opening a PR for a device, SoC BSP, or kernel repository is not considered closed until its in-repo bilingual `README.md` / `README.zh-CN.md` (when interfaces, build commands, or layout change) and the following 6 cross-repo items are synchronized. Keep the PR in `Draft` status until self-testing and documentation sync are complete:

1. **Official Site (`PaeoniaOS/docs`)**: Update bilingual device pages, the device support matrix, and `docs/public/llms.txt`.
2. **Flagship Hub (`PaeoniaOS/PaeoniaOS`)**: Sync `manifests/devices.toml` and bilingual `README*.md`.
3. **Device Registry (`PaeoniaOS/devices`)**: Sync `PORTING-MATRIX.md`, `PORTING-MATRIX.zh-CN.md`, and `devices/<vendor>/<codename>/device.yaml`.
4. **Organization Profile (`PaeoniaOS-Devices/.github`)**: Update `profile/README.md` and `profile/README.zh-CN.md` when public repository topology or stage status changes.
5. **Sibling Public `*-bsp` / `*-kernel` Cross-Links**: Align mutual links across paired public BSP and kernel repositories and remove transitional "pending merge" wording.
6. **Private Repo Hygiene & Zero Blobs**: Reference private repositories (`*-overlay`, `*-firmware`, `*-dev`, `qualcomm-common`) in inline code only with zero 404 external links and zero proprietary binaries.
