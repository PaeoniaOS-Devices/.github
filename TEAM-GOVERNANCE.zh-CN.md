[English](TEAM-GOVERNANCE.md) | **简体中文**

# PaeoniaOS-Devices 芯片移植团队治理规范

## 1. 统一仓库命名规范

| 命名规则 | 许可证 | 职责范围 |
| :--- | :--- | :--- |
| `<厂商>-<芯片>-bsp` | `Apache-2.0` | 同芯片共享用户态硬件适配（`common/`）与同芯多机型板级配置（`profiles/<厂商>/<代号>/`）。 |
| `<厂商>-<芯片>-kernel` | `GPL-2.0-only` | Linux 内核补丁栈（`patches/`）、纯文本设备树或 ACPI 覆盖层（`dts/` 或 `overlays/`）以及树外内核模块 C 源码（`modules/` 或 `kmod/`）。 |
| `<厂商>-<代号>-overlay`（可选） | `Apache-2.0` | 仅当独立外部开发者单独维护某台同芯片兄弟机型时创建，存放轻量板级覆盖配置。 |

## 2. 新芯片团队入驻流程

1. 在主组织 [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github/issues) 提交 **New Device / Silicon Intake** Issue，附带 Stage 0 或 Stage 1 实测记录。
2. 主组织维护者在 `PaeoniaOS-Devices` 下创建 `<厂商>-<芯片>-bsp` 与 `<厂商>-<芯片>-kernel`，并仅向专属团队 `@PaeoniaOS-Devices/team-<厂商>-<芯片>` 授予 `Maintain` 权限。
3. 启用跨组织复用门禁 `PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main` 与 `main` 分支保护。
4. 在主组织 [`PaeoniaOS/devices/devices/<厂商>/<代号>/`](https://github.com/PaeoniaOS/devices) 提交通过 Schema 校验的机型档案。

## 3. 严禁跨仓复制契约

设备分组织下的仓库**严禁拷贝** `PaeoniaOS/core`、`PaeoniaOS/recovery`、`PaeoniaOS/builder`、`PaeoniaOS/gki-sdk` 或 `PaeoniaOS/uniodeck` 中的跨芯片通用模块；统一通过 `device.yaml` 的 `compatibility` 版本声明与文档链接协同引用。
