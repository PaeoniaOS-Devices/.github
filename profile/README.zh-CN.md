[English](https://github.com/PaeoniaOS-Devices/.github/blob/main/profile/README.md) | **简体中文**

<p align="center">
  <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/paeonia-icon.svg" width="72" height="72" alt="PaeoniaOS 标志" />
</p>

<h1 align="center">PaeoniaOS-Devices</h1>

<p align="center">
  面向非原生硬件移植 HarmonyOS 与 OpenHarmony 的芯片平台适配（BSP）、内核补丁栈与机型覆盖层组织
</p>

<p align="center">
  <a href="https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml"><img alt="CI 状态" src="https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml/badge.svg" /></a>
  <a href="https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md"><img alt="零闭源固件" src="https://img.shields.io/badge/%E9%97%AD%E6%BA%90%E5%9B%BA%E4%BB%B6-0_%E5%AD%97%E8%8A%82-23644C" /></a>
  <a href="https://paeoniaos.com/zh/devices/"><img alt="文档站" src="https://img.shields.io/badge/%E6%96%87%E6%A1%A3-paeoniaos.com-D62846" /></a>
</p>

<p align="center">
  <a href="https://github.com/PaeoniaOS/PaeoniaOS"><strong>PaeoniaOS/PaeoniaOS</strong></a> |
  <a href="https://paeoniaos.com/zh/devices/">支持设备总览</a> |
  <a href="https://github.com/PaeoniaOS/devices/blob/main/PORTING-MATRIX.zh-CN.md">在研矩阵</a> |
  <a href="https://github.com/PaeoniaOS-Devices/.github/blob/main/TEAM-GOVERNANCE.zh-CN.md">团队治理</a> |
  <a href="https://github.com/PaeoniaOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md">移植规范</a>
</p>

> [!NOTE]
> **把鸿蒙带到更多设备。** PaeoniaOS **并非独立操作系统**或发行版，不开发新操作系统。本组织公开仓库仅存放源码、清单与纯文本设备树叠加层，不托管任何闭源固件或商业系统镜像，详见 [`PaeoniaOS/.github/LEGAL.zh-CN.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md)。

## `2+2` 仓库分层与工作区同步流程

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-zh-light.svg" />
    <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-zh-light.svg" alt="PaeoniaOS 2+2 移植架构与工作区同步流程" width="100%" />
  </picture>
</p>

## 组织架构与协作机制

- **与主组织核心层分离**：跨芯片运行时、图形恢复环境、构建工具与公共驱动池统一位于 [`PaeoniaOS`](https://github.com/PaeoniaOS)；具体芯片平台与机型仓库集中托管于本组织，严禁跨仓复制通用代码。
- **`2+2` 仓库分层**：每个芯片平台对应 `<厂商>-<芯片>-bsp`（`Apache-2.0`）与 `<厂商>-<芯片>-kernel`（`GPL-2.0-only`）；每台具体机型配套 `<品牌>-<代号>-overlay`（`Apache-2.0`）与永久私有的 `<品牌>-<代号>-firmware` 固件隔离仓；跨代共享用户态模块放在 `<厂商>-common`（如 `qualcomm-common`）。
- **透明互看与精准审阅**：`@PaeoniaOS-Devices/team-all-porters` 对组织内全部 **47/47 座活跃私仓**开放 `triage` 只读互看，写权限（`maintain`）按芯片平台归属各 `team-<厂商>-<芯片>` 团队；全组织 `.github/CODEOWNERS` 统一单人精准归属，需协同审阅时按需手动 `@`，避免团队邮件打扰。
- **双流派与孵化期门禁**：并列支持原生 OHOS `BUILD.gn` 软链与 **路线 B（本地 BYOF）** 覆层构建；私有孵化仓启用 `reusable-hygiene-gate.yml@main`（`incubation_mode: true`），毕业转公前须经零二进制干净历史导出。
- **尊重原作者自治**：组织仅初始化干净合规空骨架，各维护者按自身节奏迁入代码并完整保留原始署名。

## 活跃芯片平台（9 芯片平台 / 13 机型）

完整在研花名册见 [`PaeoniaOS/devices/PORTING-MATRIX.zh-CN.md`](https://github.com/PaeoniaOS/devices/blob/main/PORTING-MATRIX.zh-CN.md)。

| 芯片平台（SoC） | 用户态 BSP（`Apache-2.0`） | 纯源码内核与设备树（`GPL-2.0-only`） | 在研机型 |
| :--- | :--- | :--- | :--- |
| **小米玄戒 `XRING O1`** | [`xiaomi-xring-o1-bsp`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp) | [`xiaomi-xring-o1-kernel`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-kernel) | 小米 15S Pro（`dijun`，Stage 3）、小米平板 7 Ultra（`jinghu`）、小米平板 7S Pro 12.5（`violin`） |
| **海思麒麟 `Charlotte`** | [`hisilicon-charlotte-bsp`](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-bsp) | [`hisilicon-charlotte-kernel`](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-kernel) | 华为擎云 L420x（`qingyun-l420x`，Stage 1）、华为 MatePad Air 2024 柔光版（`bky-w20n`，Stage 3） |
| **高通骁龙平台** | `qualcomm-{sm8850,sm8550,sm8250,sdm660}-bsp` + `qualcomm-common` | `qualcomm-{sm8850,sm8550,sm8250,sdm660}-kernel` | 一加平板 3 Pro（`opd2513`）、荣耀 WIN（`aap-an00`）、小米平板 6S Pro 12.4（`sheng`）、华为 MatePad 11（`dby-w09`）、小米平板 5 Pro（`elish`）、OPPO R11s（`r11s`） |
| **联发科天玑 `MT6855`** | `mediatek-mt6855-bsp` | `mediatek-mt6855-kernel` | 摩托罗拉 Moto G54 5G（`cancunf`） |
| **Apple `A9`** | `apple-a9-bsp` | `apple-a9-kernel` | Apple iPhone 6s / 6s Plus（`snowcastle`，Stage 1-2） |

<details>
<summary>重点真机实测口径与 XRING O1 开源 K/U/F 伴生仓</summary>

- **小米 15S Pro（`dijun`）**：Stage 3 硬件适配已在 Linux `6.18` LTS 基线实机验证 Day-0 `SELinux Enforcing=1`（`neverallow == 0`），详见 [机型专题](https://paeoniaos.com/zh/devices/xiaomi-dijun) 与 [硬件驱动总表](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp/blob/main/profiles/xiaomi/dijun/HARDWARE.zh-CN.md)。
- **华为擎云 L420x（`qingyun-l420x`）**：基于未改原厂 UOS `5.10.97` 内核与可选 `ion_compat.c` 实现 Stage 1 CPU/DRM 实时帧，网口 SSH/SCP 为主、`/dev/sdd7` 存数据；原生桌面受阻于 `SA10`，GPU/HVGR 未启动，GPL-3.0 HDI VDI 已排除（[机型专题](https://paeoniaos.com/zh/devices/huawei-qingyun-l420x)）。
- **华为 MatePad Air 2024 柔光版（`bky-w20n`）**：Stage 3 双轨 `Kirin T90`（`hisilicon,charlotte`）适配：`Linux 6.18.67-lts` Fix 4-P2（144Hz/HVGR/触控主动笔/Wi-Fi BT/Audio DSP；`sdd87` fail-closed `NO-GO` 默认 `tmpfs`）、`Linux 5.10.43 #20`（H1-B2 TEEOS / `49fbc428` 桥接；相机阶段 2 `0x1005 bit 17` 待收口）与原生 HarmonyOS 7.0 `SLG .130` V2.5（`SELinux Enforcing=1`、人脸解锁、`OmniSU`；7 条 `ThermalHdi` `getattr` AVC 待补）（[机型专题](https://paeoniaos.com/zh/devices/huawei-bky-w20n) | [机型清单](https://github.com/PaeoniaOS/devices/tree/main/devices/huawei/bky-w20n) | [硬件状态表](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-bsp/blob/main/profiles/huawei/bky-w20n/HARDWARE.zh-CN.md) | [内核仓](https://github.com/PaeoniaOS-Devices/hisilicon-charlotte-kernel)）。
- **私有孵化平台**：高通（`SM8850`/`SM8550`/`SM8250`/`SDM660` 及 `qualcomm-common`）、联发科 `MT6855` 与 Apple `A9`（`S8000`/`S8003`，16 KiB 页主线内核已点亮 OHOS 桌面与实验性 PowerVR Vulkan）均处于私有孵化阶段。
- **玄戒 `XRING O1` 开源伴生仓（`Hi-Jiajun`）**：
  - [`xiaomi-xring-o1-kernel-modules`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-kernel-modules)（`GPL-2.0-only`，K 轨内核模块）
  - [`xiaomi-xring-o1-user-drivers`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-user-drivers)（`Apache-2.0` / `MIT` + IPC 隔离 `modem-gpl2/`，U 轨用户态驱动）
  - [`xiaomi-xring-o1-firmware`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-firmware)（`Apache-2.0 OR MIT`，零二进制 F 轨固件安全校验工具）
  - [`xiaomi-dijun-devicetree`](https://github.com/Hi-Jiajun/xiaomi-dijun-devicetree)（`GPL-2.0-only` + `MIT` 工具，纯文本设备树）
  - [`mt6639-wifi7-dijun`](https://github.com/Hi-Jiajun/mt6639-wifi7-dijun)（`GPL-3.0`，跨同芯 `MT6639` Wi-Fi 7 / LE Audio 研究）

</details>

## 参考资料与致谢

- 厂商开源内核与上游文档：[Xiaomi Kernel OpenSource（MiCode）](https://github.com/MiCode/Xiaomi_Kernel_OpenSource)、[Huawei Open Source Release Center](https://consumer.huawei.com/en/opensource/)、[Linux 内核](https://www.kernel.org/)、[OpenHarmony 官网](https://www.openharmony.cn/) 与 [Android GKI](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image)
- 社区适配参考：[`edk2-msm`（Renegade Project）](https://github.com/edk2-porting/edk2-msm)、[`flyqie/L410-HarmonyOS-Adaptations`](https://github.com/flyqie/L410-HarmonyOS-Adaptations) 与 [paeoniaos.com/zh/community/references](https://paeoniaos.com/zh/community/references)

## 规范与社区

- **文档与治理**：[支持设备总览](https://paeoniaos.com/zh/devices/) | [团队治理规范](https://github.com/PaeoniaOS-Devices/.github/blob/main/TEAM-GOVERNANCE.zh-CN.md) | [开源合规准则](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md) | [设备移植指南](https://github.com/PaeoniaOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md)
- **交流渠道**：[GitHub Discussions](https://github.com/PaeoniaOS/PaeoniaOS/discussions) | QQ 群 `913205784` | [个人赞赏（`@Hi-Jiajun`）](https://github.com/Hi-Jiajun/Hi-Jiajun)
