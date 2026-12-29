[English](CONTRIBUTING.md) | **简体中文**

# PaeoniaOS-Devices 贡献指南

本组织下所有仓库统一遵循 [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github) 的开源工程与合规标准：

1. **强制 DCO 1.1 签署**：每次提交请使用 `git commit -s` 附带 `Signed-off-by: Name <email>` 签署行。
2. **标准 SPDX 协议头**：新增源码顶部请标注对应的 `SPDX-License-Identifier: Apache-2.0`（`*-bsp` / `*-overlay`）或 `GPL-2.0-only`（`*-kernel`）。
3. **零专有二进制与零隐私泄漏**：严禁提交任何 `.so`、`.ko`、`.img`、`.dtb`、`.dtbo`、`.aml`、`.ta` 或闭源固件，公开日志与配置请脱敏序列号、IMEI、MAC 与个人开发机路径。
4. **完整规范**：详见 [`PaeoniaOS/.github/CONTRIBUTING.zh-CN.md`](https://github.com/PaeoniaOS/.github/blob/main/CONTRIBUTING.zh-CN.md)、[`LEGAL.zh-CN.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md) 与 [`TEAM-GOVERNANCE.zh-CN.md`](TEAM-GOVERNANCE.zh-CN.md)。

## 提交与 PR 联动更新文档规范（设备仓 6 项收口清单）

凡向设备、芯片 BSP 或内核仓推送代码、推进阶段状态或发起发布类 PR，除本仓接口、构建命令或目录改动须同步双语 `README.md` / `README.zh-CN.md` 外，必须一并核对以下 6 项跨仓联动收口；未完成本地自测与文档同步前保持 `Draft` PR，不宣告完整收口：

1. **官网文档（`PaeoniaOS/docs`）**：同步双语机型页、设备总表与 `docs/public/llms.txt`。
2. **旗舰主仓（`PaeoniaOS/PaeoniaOS`）**：同步 `manifests/devices.toml` 与双语 `README*.md`。
3. **机型登记仓（`PaeoniaOS/devices`）**：同步 `PORTING-MATRIX.md`、`PORTING-MATRIX.zh-CN.md` 与 `devices/<厂商>/<代号>/device.yaml`。
4. **组织主页（`PaeoniaOS-Devices/.github`）**：按需更新 `profile/README.md` 与 `profile/README.zh-CN.md`。
5. **兄弟公开仓互链（`*-bsp` / `*-kernel`）**：对齐配对公开仓互相引用链接，并消除“待合入”等过渡表述。
6. **私有仓规范与零闭源二进制**：私有仓（`*-overlay`、`*-firmware`、`*-dev`、`qualcomm-common`）仅用行内代码标注，保持零 404 外链与零闭源二进制。
