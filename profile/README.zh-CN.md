[English](https://github.com/PaeoniaOS-Devices/.github/blob/main/profile/README.md) | **简体中文**

<p align="center">
  <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/logo.svg" width="72" height="72" alt="PaeoniaOS 徽章" />
</p>

<h1 align="center">PaeoniaOS-Devices 设备与芯片移植分组织</h1>

<p align="center">
  <strong>把鸿蒙带到更多设备：面向 HarmonyOS 与 OpenHarmony 移植的设备硬件适配与内核仓库组织（<a href="https://github.com/PaeoniaOS">PaeoniaOS</a>，非独立操作系统）</strong>
</p>

<p align="center">
  <a href="https://paeoniaos.com/zh/devices/">支持设备文档站</a> |
  <a href="https://paeoniaos.com/zh/devices/xiaomi-dijun">Xiaomi 15S Pro（dijun）专题</a> |
  <a href="https://github.com/PaeoniaOS/devices">机型登记总库</a> |
  <a href="https://github.com/PaeoniaOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md">设备移植指南</a>
</p>

> **项目定位与合规说明**：**把鸿蒙带到更多设备。** PaeoniaOS **并非独立操作系统**，而是将 HarmonyOS 与 OpenHarmony 移植到非原生硬件的开源项目（提供硬件适配层、内核校验、图形恢复与测试工具）。当前处于早期迭代阶段，公开仓库不托管闭源固件或商业预编译镜像；完整合规与非官方关联说明见 [`LEGAL.zh-CN.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md)。

---

## 1. `PaeoniaOS-Devices` 定位

- **核心工具链与跨芯片公共池分离**：跨芯片通用仓库（[`PaeoniaOS/core`](https://github.com/PaeoniaOS/core)、[`PaeoniaOS/ohos-kernel-drivers`](https://github.com/PaeoniaOS/ohos-kernel-drivers)、[`PaeoniaOS/mesa-ohos`](https://github.com/PaeoniaOS/mesa-ohos)、[`PaeoniaOS/recovery`](https://github.com/PaeoniaOS/recovery)、[`PaeoniaOS/builder`](https://github.com/PaeoniaOS/builder)、[`PaeoniaOS/gki-sdk`](https://github.com/PaeoniaOS/gki-sdk)、[`PaeoniaOS/devices`](https://github.com/PaeoniaOS/devices)、[`PaeoniaOS/plugin`](https://github.com/PaeoniaOS/plugin)、[`PaeoniaOS/docs`](https://github.com/PaeoniaOS/docs)）位于主组织 [`PaeoniaOS`](https://github.com/PaeoniaOS)；具体芯片平台与机型仓集中托管于本组织。
- **2+2 标准仓库体系与 `<厂商>-common`**：每个芯片族对应成对仓库（`<芯片厂商>-<芯片>-bsp` 采用 `Apache-2.0`，`<芯片厂商>-<芯片>-kernel` 采用 `GPL-2.0-only`），每台具体机型标配 `<品牌>-<代号>-overlay`（`Apache-2.0`）与永久私有 `<品牌>-<代号>-firmware`（严禁翻公）；跨代同厂共享模块归口 `<厂商>-common`（如 `qualcomm-common`）。
- **全员私仓透明互读、分权写权限与单人精准 `CODEOWNERS`**：`@PaeoniaOS-Devices/team-all-porters` 对组织内全部 **47/47 座活跃私仓**（含 `overlay` 与 `firmware`）开放 `triage` 只读互看，写权限（`maintain`）按芯片归属各 `team-<芯片厂商>-<芯片>` 团队；`.github/CODEOWNERS` 全组织统一采用单人精准归属（默认单人 + 多机共享芯片按机型子目录归属，严禁写入 `@PaeoniaOS-Devices/team-*`），芯片团队保留 `maintain` 权限按需手动 `@` 请审，杜绝全员自动邮件轰炸。
- **双流派并行与孵化期轻量 CI**：并列支持「原生 OHOS `BUILD.gn` 软链流派」与「方式 B `BYOF` 覆层流派」；私有孵化仓启用 `reusable-hygiene-gate.yml@main`（`incubation_mode: true`），毕业转公前须走零二进制干净历史脱敏导出。
- **尊重原作者自治**：本组织仅预置干净合规骨架，外部维护者按自身节奏自主迁移业务代码并完整保留原始署名。

---

## 2. 活跃芯片族

完整 9 大芯片组、13 台在研机型花名册见 [`PaeoniaOS/devices/PORTING-MATRIX.zh-CN.md`](https://github.com/PaeoniaOS/devices/blob/main/PORTING-MATRIX.zh-CN.md)（包含私有孵化中的高通 `SDM660`/`SM8250`/`SM8550`/`SM8850`、`qualcomm-common`、联发科 `MT6855` 与 Apple `A9`）。

| 芯片平台 | 用户态硬件适配仓（`Apache-2.0`） | 纯源码内核与设备树仓（`GPL-2.0-only`） | 公开与私有孵化中的设备 |
| :--- | :--- | :--- | :--- |
| **小米玄戒 `XRING O1`** | [`xiaomi-xring-o1-bsp`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp) | [`xiaomi-xring-o1-kernel`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-kernel) | Xiaomi 15S Pro（`dijun`，Stage 3，已验证 Day-0 `SELinux Enforcing=1`，[硬件驱动总表](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp/blob/main/profiles/xiaomi/dijun/HARDWARE.zh-CN.md)、[官网机型专题](https://paeoniaos.com/zh/devices/xiaomi-dijun)）；Xiaomi Pad 7 Ultra（`jinghu`，私有孵化）；小米平板 7S Pro 12.5（`violin`，`@ChaYeWuu`，私有孵化） |
| **海思麒麟 `Charlotte`（`Kirin 9000S / 9000C / T90`）** | [`hisilicon-charlotte-bsp`](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-bsp) | [`hisilicon-charlotte-kernel`](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-kernel) | 华为擎云 L420x（`qingyun-l420x`，Stage 1：原厂 UOS `5.10.97-arm64-desktop-full` 未改内核 + 空补丁序列 + 可选 `ion_compat.c`，CPU/DRM 已出实时帧、网口 SSH/SCP 为主、`/dev/sdd7` 数据盘；原生 OpenHarmony 桌面受阻于 `SA10`，`GPU/HVGR` 未开始，已按许可排除 GPL-3.0 衍生 HDI VDI，[硬件状态表](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-bsp/blob/main/profiles/huawei/qingyun-l420x/HARDWARE.zh-CN.md)、[官网机型专题](https://paeoniaos.com/zh/devices/huawei-qingyun-l420x)）；华为 MatePad Air 2024 柔光版（`bky-w20n`，私有孵化） |
| **高通骁龙 `SM8850` / `SM8550` / `SM8250` / `SDM660`** | `qualcomm-{sm8850,sm8550,sm8250,sdm660}-bsp` + `qualcomm-common`（私有孵化） | `qualcomm-{sm8850,sm8550,sm8250,sdm660}-kernel`（私有孵化） | 一加平板 3 Pro（`opd2513`）、荣耀 WIN（`aap-an00`）、小米平板 6S Pro 12.4（`sheng`）、华为 MatePad 11（`dby-w09`）、小米平板 5 Pro（`elish`）、OPPO R11s（`r11s`，`team-qualcomm-sdm660`） |
| **联发科天玑 `MT6855`** | `mediatek-mt6855-bsp`（私有孵化） | `mediatek-mt6855-kernel`（私有孵化） | 摩托罗拉 Moto G54 5G（`cancunf`，`team-mediatek-mt6855`） |
| **Apple `A9`（`S8000 / S8003`）** | `apple-a9-bsp`（私有孵化） | `apple-a9-kernel`（私有孵化） | Apple iPhone 6s / 6s Plus（`snowcastle`，`team-apple-a9`，已实机进入 OHOS 7.0 桌面与实验性 PowerVR 硬件加速） |

> **最新真机实测口径**：Xiaomi 15S Pro（`dijun`）Stage 3 硬件适配已通过 **Day-0 `SELinux Enforcing=1`** 实机验证（`neverallow == 0`），详见 [支持设备总览](https://paeoniaos.com/zh/devices/) 与 [Xiaomi 15S Pro 机型专题](https://paeoniaos.com/zh/devices/xiaomi-dijun)。

---

## 3. 玄戒 `XRING O1` 开源配套驱动与固件独立轨

配合双组织架构，维护者 `@Hi-Jiajun` 同步公开了零厂商闭源二进制的纯源码内核模块、操作系统中立用户态驱动与开源固件工具（K/U/F 三仓当前为 `v0.1.0`）以及独立设备树仓（当前为 `v0.2.0`）：

| 公开伴生仓库 | 许可证 | 核心定位与覆盖范围 |
| :--- | :--- | :--- |
| [`Hi-Jiajun/xiaomi-xring-o1-kernel-modules`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-kernel-modules) | `GPL-2.0-only` | Linux 6.18 XRING O1 纯源码内核驱动模块、`6.18.32-4k` 与 `6.18.67-4k` LTS 零 KMI 漂移补丁、同源分支找回模块与 KUnit / L1-L3 离线验证门禁（`v0.1.0`）。 |
| [`Hi-Jiajun/xiaomi-xring-o1-user-drivers`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-user-drivers) | `Apache-2.0` / `Apache-2.0 OR MIT`（`modem-gpl2/` 独立 `GPL-2.0-only`） | 跨系统用户态硬件驱动集合（`open-batterysecret`、`vpu-stateless`、`npu-nnrt`、`npu-timvx-aot`、`camera-cdi` 与严格 IPC 隔离的 `modem-gpl2`；`v0.1.0`）。 |
| [`Hi-Jiajun/xiaomi-xring-o1-firmware`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-firmware) | `Apache-2.0 OR MIT` | 零原厂闭源二进制的开源固件工具链、安全校验器与协处理器构建脚本（`cirrus-csdsp`、`vdsp-xrp`、`isp-overlay`；`v0.1.0`）。 |
| [`Hi-Jiajun/xiaomi-dijun-devicetree`](https://github.com/Hi-Jiajun/xiaomi-dijun-devicetree) | `GPL-2.0-only`（工具脚本 `MIT`） | 小米 15S Pro 纯文本设备树（`base.dts` 与 8 份 `dtbo/*.dts`）、`dt-bindings/xring/`、KMI `.symvers` 与 HyperOS 2/3/4 兼容内核栈（`v0.2.0`）。 |

---

## 4. 规范与社区入口

- [官方文档设备总览（`docs/zh/devices/`）](https://paeoniaos.com/zh/devices/) | [开源合规准则](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md) | [设备移植指南与状态分级](https://github.com/PaeoniaOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md)
- [芯片团队治理规范](https://github.com/PaeoniaOS-Devices/.github/blob/main/TEAM-GOVERNANCE.zh-CN.md) | [机型总登记处（`PaeoniaOS/devices`）](https://github.com/PaeoniaOS/devices)
- **社区渠道**：[GitHub Discussions](https://github.com/PaeoniaOS/.github/discussions) | QQ 群 `913205784` | [个人赞赏（`@Hi-Jiajun`，见主页 README 折叠栏）](https://github.com/Hi-Jiajun/Hi-Jiajun)
