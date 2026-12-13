[English](https://github.com/UniOHOS-Devices/.github/blob/main/profile/README.md) | **简体中文**

<p align="center">
  <img src="https://raw.githubusercontent.com/UniOHOS/.github/main/brand/logo.svg" width="72" height="72" alt="UniOHOS 徽章" />
</p>

<h1 align="center">UniOHOS-Devices 设备与芯片移植分组织</h1>

<p align="center">
  <strong><a href="https://github.com/UniOHOS">UniOHOS</a> 专属芯片平台硬件适配与内核移植组织</strong>
</p>

<p align="center">
  <a href="https://uniohos.github.io/docs/zh/devices/">支持设备文档站</a> |
  <a href="https://uniohos.github.io/docs/zh/devices/xiaomi-dijun">Xiaomi 15S Pro (dijun) 专题</a> |
  <a href="https://github.com/UniOHOS/devices">机型登记总库</a> |
  <a href="https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md">设备移植指南</a>
</p>

> **开发阶段与合规说明**：UniOHOS 处于早期迭代阶段，接口与目录结构仍可能调整。公开仓库仅存放开源代码、构建配方与文档，不托管任何闭源固件或商业预编译镜像；完整合规与非官方关联说明见 [`LEGAL.zh-CN.md`](https://github.com/UniOHOS/.github/blob/main/LEGAL.zh-CN.md)。

---

## 1. `UniOHOS-Devices` 定位

- **核心平台与设备适配分离**：跨芯片核心、恢复、测试台与插件仓（[`UniOHOS/core`](https://github.com/UniOHOS/core)、[`UniOHOS/recovery`](https://github.com/UniOHOS/recovery)、[`UniOHOS/builder`](https://github.com/UniOHOS/builder)、[`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk)、[`UniOHOS/uniodeck`](https://github.com/UniOHOS/uniodeck)、[`UniOHOS/devices`](https://github.com/UniOHOS/devices)、[`UniOHOS/plugin`](https://github.com/UniOHOS/plugin)、[`UniOHOS/docs`](https://github.com/UniOHOS/docs)）位于主组织 [`UniOHOS`](https://github.com/UniOHOS)；具体芯片平台与机型的硬件适配及内核仓集中托管于本组织。
- **芯片团队独立授权与协议隔离**：每个芯片族对应成对仓库（`<厂商>-<芯片>-bsp` 采用 `Apache-2.0`，`<厂商>-<芯片>-kernel` 采用 `GPL-2.0-only`），并绑定专属维护团队权限。
- **同芯片多机型组织方式**：同款芯片的多台设备在单一 `main` 分支共享 1 份 `bsp`（通过 `profiles/<厂商>/<代号>/` 隔离板级配置）与 1 份 `kernel` 仓库，避免切分分叉分支；各设备在 [`UniOHOS/devices`](https://github.com/UniOHOS/devices) 登记独立机型档案，外部独立维护者也可通过 `<厂商>-<代号>-overlay` 覆盖仓协作。

---

## 2. 活跃芯片族

| 芯片平台 | 用户态硬件适配仓（`Apache-2.0`） | 纯源码内核与设备树仓（`GPL-2.0-only`） | 适配中 / 已接入设备 |
| :--- | :--- | :--- | :--- |
| **小米玄戒 `XRING O1`** | [`xiaomi-xring-o1-bsp`](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-bsp) | [`xiaomi-xring-o1-kernel`](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-kernel) | Xiaomi 15S Pro（`dijun`，Stage 3，已验证 Day-0 `SELinux Enforcing=1` Verified，[硬件驱动总表](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-bsp/blob/main/profiles/xiaomi/dijun/HARDWARE.zh-CN.md)、[官网机型专题](https://uniohos.github.io/docs/zh/devices/xiaomi-dijun)） |
| **海思麒麟 `Kirin 9000C`** | [`hisilicon-kirin9000c-bsp`](https://github.com/UniOHOS-Devices/hisilicon-kirin9000c-bsp) | [`hisilicon-kirin9000c-kernel`](https://github.com/UniOHOS-Devices/hisilicon-kirin9000c-kernel) | 华为擎云 L420x（`qingyun-l420x`，Stage 1 初始建仓，[硬件状态表](https://github.com/UniOHOS-Devices/hisilicon-kirin9000c-bsp/blob/main/profiles/huawei/qingyun-l420x/HARDWARE.zh-CN.md)） |

> **最新真机实测口径**：Xiaomi 15S Pro（`dijun`）Stage 3 硬件适配已通过 **Day-0 SELinux Enforcing=1 Verified** 实机验证（`neverallow == 0`），详见 [支持设备总览](https://uniohos.github.io/docs/zh/devices/) 与 [Xiaomi 15S Pro 机型专题](https://uniohos.github.io/docs/zh/devices/xiaomi-dijun)。

---

## 3. 玄戒 `XRING O1` 开源配套驱动与固件独立轨

配合双组织架构，维护者 `@Hi-Jiajun` 同步公开了零厂商闭源二进制的纯源码内核模块、操作系统中立用户态驱动与开源固件工具（K/U/F 三仓当前为 `v0.1.0`）以及独立设备树仓（当前为 `v0.2.0`）：

| 公开伴生仓库 | 许可证 | 核心定位与覆盖范围 |
| :--- | :--- | :--- |
| [`Hi-Jiajun/xiaomi-xring-o1-kernel-modules`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-kernel-modules) | `GPL-2.0-only` | Linux 6.18 XRING O1 纯源码内核驱动模块、`6.18.32-4k` 零 KMI 漂移补丁、同源分支找回模块与 KUnit / L1-L3 离线验证门禁（`v0.1.0`）。 |
| [`Hi-Jiajun/xiaomi-xring-o1-user-drivers`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-user-drivers) | `Apache-2.0` / `Apache-2.0 OR MIT`（`modem-gpl2/` 独立 `GPL-2.0-only`） | 跨系统用户态硬件驱动集合（`open-batterysecret`、`vpu-stateless`、`npu-nnrt`、`npu-timvx-aot`、`camera-cdi` 与严格 IPC 隔离的 `modem-gpl2`；`v0.1.0`）。 |
| [`Hi-Jiajun/xiaomi-xring-o1-firmware`](https://github.com/Hi-Jiajun/xiaomi-xring-o1-firmware) | `Apache-2.0 OR MIT` | 零原厂闭源二进制的开源固件工具链、安全校验器与协处理器构建脚本（`cirrus-csdsp`、`vdsp-xrp`、`isp-overlay`；`v0.1.0`）。 |
| [`Hi-Jiajun/xiaomi-dijun-devicetree`](https://github.com/Hi-Jiajun/xiaomi-dijun-devicetree) | `GPL-2.0-only`（工具脚本 `MIT`） | 小米 15S Pro 纯文本设备树（`base.dts` 与 8 份 `dtbo/*.dts`）、`dt-bindings/xring/`、KMI `.symvers` 与 HyperOS 2/3/4 兼容内核栈（`v0.2.0`）。 |

---

## 4. 规范与社区入口

- [官方文档设备总览（`docs/zh/devices/`）](https://uniohos.github.io/docs/zh/devices/) | [开源合规准则](https://github.com/UniOHOS/.github/blob/main/LEGAL.zh-CN.md) | [设备移植指南与状态分级](https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md)
- [芯片团队治理规范](https://github.com/UniOHOS-Devices/.github/blob/main/TEAM-GOVERNANCE.zh-CN.md) | [机型总登记处（`UniOHOS/devices`）](https://github.com/UniOHOS/devices)
- **社区渠道**：[GitHub Discussions](https://github.com/UniOHOS/.github/discussions) | QQ 群 `913205784` | [Telegram](https://t.me/UniOHOS) | [个人赞赏（`@Hi-Jiajun`）](https://github.com/Hi-Jiajun/Hi-Jiajun/blob/main/SPONSOR.zh-CN.md)
