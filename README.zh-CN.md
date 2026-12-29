[English](README.md) | **简体中文**

<p align="center">
  <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/paeonia-icon.svg" width="68" height="68" alt="PaeoniaOS 标志" />
</p>

<h1 align="center">PaeoniaOS-Devices/.github</h1>

<p align="center">
  PaeoniaOS-Devices 芯片移植分组织的公开主页、2+2 团队治理规范与默认模板仓库
</p>

<p align="center">
  <a href="https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml"><img alt="CI 状态" src="https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml/badge.svg" /></a>
  <a href="LICENSE"><img alt="许可证：MIT" src="https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-MIT-23644C" /></a>
  <a href="https://paeoniaos.com/zh/devices/"><img alt="文档站" src="https://img.shields.io/badge/%E6%96%87%E6%A1%A3-paeoniaos.com-D62846" /></a>
</p>

<p align="center">
  <a href="profile/README.zh-CN.md">组织主页</a> |
  <a href="TEAM-GOVERNANCE.zh-CN.md">团队治理</a> |
  <a href="https://paeoniaos.com/zh/devices/">设备总览</a> |
  <a href="https://github.com/PaeoniaOS/.github">PaeoniaOS/.github</a>
</p>

> [!NOTE]
> **把鸿蒙带到更多设备。** PaeoniaOS **并非独立操作系统**或发行版，不开发新操作系统。本组织公开仓库仅收录源码与文档，不含闭源固件或商业镜像，详见 [`PaeoniaOS/.github/LEGAL.zh-CN.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md)。

## `2+2` 芯片与机型分层架构

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-zh-light.svg" />
    <img src="https://raw.githubusercontent.com/PaeoniaOS/.github/main/brand/diagrams/porting-2plus2-zh-light.svg" alt="PaeoniaOS 2+2 移植架构与工作区同步流程" width="100%" />
  </picture>
</p>

## 仓库内容

| 路径 | 职责 |
| :--- | :--- |
| [`profile/README.zh-CN.md`](profile/README.zh-CN.md)（[English](profile/README.md)） | `PaeoniaOS-Devices` 组织公开主页与活跃芯片平台总览。 |
| [`TEAM-GOVERNANCE.zh-CN.md`](TEAM-GOVERNANCE.zh-CN.md)（[English](TEAM-GOVERNANCE.md)） | `2+2` 仓库命名规范、权限隔离、CI 保险丝与入驻流程。 |
| [`CONTRIBUTING.zh-CN.md`](CONTRIBUTING.zh-CN.md)（[English](CONTRIBUTING.md)） | DCO 1.1 提交签名与协作说明。 |
| [`CODE_OF_CONDUCT.zh-CN.md`](CODE_OF_CONDUCT.zh-CN.md) 与 [`SECURITY.zh-CN.md`](SECURITY.zh-CN.md) | 社区行为准则与安全漏洞私密披露路径。 |
| [`.github/`](.github/) | 默认 Issue/PR 模板、单人精准 `CODEOWNERS`、Dependabot 与共享 CI 入口。 |

## 新芯片仓快速接入

```yaml
# 在新芯片仓库 .github/workflows/ci.yml 中引用双组织通用门禁
jobs:
  hygiene:
    uses: PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main
```

```bash
# 本地提交附带 DCO 1.1 签名
git commit -s -m "feat(bsp): add board profile"
```

> **CI 校验边界**：公开 CI 运行共享 `reusable-hygiene-gate.yml`（可见性保险丝、零二进制、脱敏与规范链接、DCO 1.1）；**不**校验 GitHub 团队 ACL、私有孵化仓内容或 BSP/内核编译。

> [!TIP]
> 芯片与机型仓库严禁复制 `PaeoniaOS/core`、`PaeoniaOS/recovery`、`PaeoniaOS/builder`、`PaeoniaOS/gki-sdk`，或 RFC 共享池骨架仓 `PaeoniaOS/ohos-kernel-drivers` 与 `PaeoniaOS/mesa-ohos` 中的跨芯片通用模块。

## 参考资料与致谢

- 上游标准与平台：[OpenHarmony 官网](https://www.openharmony.cn/)、[Linux 内核](https://www.kernel.org/)、[SPDX 协议清单](https://spdx.org/licenses/) 与 [DCO 1.1](https://developercertificate.org/)
- 完整 52 条上游参考资料目录：[paeoniaos.com/zh/community/references](https://paeoniaos.com/zh/community/references)

## 相关链接与协议

- 文档与主组织：[`paeoniaos.com/zh/devices/`](https://paeoniaos.com/zh/devices/) | [`PaeoniaOS/PaeoniaOS`](https://github.com/PaeoniaOS/PaeoniaOS) | [`PaeoniaOS/devices`](https://github.com/PaeoniaOS/devices) | [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github)
- 开源协议：[MIT](LICENSE)。独立开源项目，与任何芯片或设备厂商无隶属关系。
