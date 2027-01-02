# AGENTS.md - PaeoniaOS-Devices/.github

## 1. Identity & Real Status
- **Repository**: `PaeoniaOS-Devices/.github` (public organization profile, `2+2` silicon team governance rules, and default templates for `PaeoniaOS-Devices`).
- **Project scope**: PaeoniaOS is **not a standalone OS**. `PaeoniaOS-Devices` organizes per-SoC and per-device bringing-up under the `2+2` repository architecture (live chipset, team, confirmed device, and active private repo counts are tracked authoritatively in `PaeoniaOS/devices/catalog/devices.json` and generated `PORTING-MATRIX*.md`).
- **Status**: Active production governance repository (`MIT` license).

## 2. Directory Ownership & Key Symbols
- `profile/README.md` & `profile/README.zh-CN.md`: Public `PaeoniaOS-Devices` organization frontpage and active chipset summary.
- `TEAM-GOVERNANCE.md` & `TEAM-GOVERNANCE.zh-CN.md`: Authoritative `2+2` repository naming (`*-bsp`, `*-kernel`, `*-overlay`, `*-firmware`, `*-dev`, `*-fw-tools`), visibility fuse, and Scheme 1 single-maintainer `CODEOWNERS` rules.
- `CONTRIBUTING*.md`, `CODE_OF_CONDUCT*.md`, `SECURITY*.md`: Bilingual contribution and security policies.
- `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/CODEOWNERS`, `.github/dependabot.yml`: Org-wide default templates and dependency config (shared templates are synced deterministically from `PaeoniaOS/.github/org-sync/sync-manifest.json` via `scripts/sync_org_templates.py`).
- `.github/workflows/{hygiene-selfcheck,pr-assistant,stale}.yml`: Callers invoking reusable workflows from `PaeoniaOS/.github@main`.

## 3. Clean-Container Verified Commands & CI Boundary
- Validate YAML syntax (`python3` `yaml.safe_load`) across `.github/workflows/*.yml`, `.github/dependabot.yml`, and `.github/ISSUE_TEMPLATE/*.yml`, and verify zero middle dots and single-maintainer `CODEOWNERS`.
- **CI verifies**: Reusable org hygiene & DCO 1.1 gate (`PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main`) on push/PR/dispatch.
- **CI does NOT verify**: GitHub team membership/ACL settings, private `*-overlay`/`*-firmware` repository contents, or any BSP/kernel compilation.

## 4. Hard Invariants
- **DCO 1.1**: Every non-merge commit requires `Signed-off-by:` (`git commit -s`).
- **SPDX firewall**: Repository files are `MIT`; never host firmware blobs or vendor binaries in any public `PaeoniaOS-Devices` repository.
- **Cross-repo sync**: Keep `profile/README*.md` and `TEAM-GOVERNANCE*.md` aligned with `PaeoniaOS/devices/PORTING-MATRIX*.md`, `PaeoniaOS/PaeoniaOS/manifests/devices.toml`, and `PaeoniaOS/docs`.
- **Zero-blob & hygiene**: Render private repos (`*-overlay`, `*-firmware`, `*-dev`, `*-private`, `qualcomm-common`) as inline code only (zero 404 hyperlinks), zero personal `/home/<user>/` paths, zero middle dots (`U+00B7`/`U+30FB`).

## 5. Anti-Hallucination & Known Limits
- `PaeoniaOS-Devices` public repos (`xiaomi-xring-o1-{bsp,kernel}`, `hisilicon-charlotte-{bsp,kernel}`) never duplicate shared code from `PaeoniaOS/{core,builder,recovery,gki-sdk}` or `[SCAFFOLD_ONLY]` shared pools (`mesa-ohos`, `ohos-kernel-drivers`).
- Private `*-firmware` repositories are permanent-private (no open-source `LICENSE`) and guarded by the CI visibility fuse.
- Do not fabricate hardware verification status; check `PaeoniaOS/devices/PORTING-MATRIX.md` and `PaeoniaOS/docs/docs/devices/` for exact device stages.

## 6. PR Discipline
- Keep PRs in `Draft` until YAML/hygiene checks pass and bilingual `README*.md` / `profile/README*.md` / `TEAM-GOVERNANCE*.md` files are synchronized.
- Never write bare GitHub user handles or org-team mentions in commits, PR bodies, or docs.
- Preserve Scheme 1 single-maintainer `.github/CODEOWNERS`; never write org-team handles into `CODEOWNERS`.
