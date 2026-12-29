[English](README.md) | **简体中文**

# PaeoniaOS-Devices/.github

[![CI 状态](https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml/badge.svg)](https://github.com/PaeoniaOS-Devices/.github/actions/workflows/hygiene-selfcheck.yml) [![最新版本](https://img.shields.io/github/v/release/PaeoniaOS-Devices/.github?include_prereleases&label=%E7%89%88%E6%9C%AC)](https://github.com/PaeoniaOS-Devices/.github/releases) [![开源许可证：MIT](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-MIT-23644C)](LICENSE) [![官方文档站](https://img.shields.io/badge/%E6%96%87%E6%A1%A3-PaeoniaOS_%E4%B8%AD%E6%96%87%E9%97%A8%E6%88%B7-D62846)](https://paeoniaos.com/zh/devices/)

> **官方文档专题**：[支持设备与芯片移植总览：PaeoniaOS 文档站](https://paeoniaos.com/zh/devices/)  
> **项目定位与合规说明**：**把鸿蒙带到更多设备。** PaeoniaOS **并非独立操作系统**，而是将 HarmonyOS 与 OpenHarmony 移植到非原生硬件的开源项目（提供硬件适配层、内核校验、图形恢复与测试工具）。当前处于早期迭代阶段，公开仓库不托管闭源固件或商业预编译镜像；完整合规与非官方关联说明见 [`LEGAL.zh-CN.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md)。

---

## 1. 治理文档与默认模板索引

| 文件 / 路径 | 核心职责 |
| :--- | :--- |
| [`profile/README.zh-CN.md`](profile/README.zh-CN.md)（[English](profile/README.md)） | `PaeoniaOS-Devices` 组织主页与活跃芯片族索引。 |
| [`TEAM-GOVERNANCE.zh-CN.md`](TEAM-GOVERNANCE.zh-CN.md)（[English](TEAM-GOVERNANCE.md)） | 仓库命名、芯片团队入驻与零重复契约。 |
| [`CONTRIBUTING.zh-CN.md`](CONTRIBUTING.zh-CN.md)（[English](CONTRIBUTING.md)） | 贡献与 DCO 签名说明。 |
| [`CODE_OF_CONDUCT.zh-CN.md`](CODE_OF_CONDUCT.zh-CN.md)（[English](CODE_OF_CONDUCT.md)） | 社区行为准则摘要。 |
| [`SECURITY.zh-CN.md`](SECURITY.zh-CN.md)（[English](SECURITY.md)） | 安全漏洞反馈路径。 |
| [`.github/FUNDING.yml`](.github/FUNDING.yml) | 组织默认 Sponsor 按钮配置，指向维护者 [`@Hi-Jiajun` 的个人主页 README 赞赏折叠栏](https://github.com/Hi-Jiajun/Hi-Jiajun)（非组织公账）。 |
| [`.github/CODEOWNERS`](.github/CODEOWNERS) 与 [`.github/dependabot.yml`](.github/dependabot.yml) | 单人精准代码审阅路由默认配置（`* @Hi-Jiajun`，杜绝全员团队自动邮件轰炸，详见 [`TEAM-GOVERNANCE.zh-CN.md`](TEAM-GOVERNANCE.zh-CN.md)）与 GitHub Actions 每周依赖自动更新配置。 |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) 与 [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | `PaeoniaOS-Devices` 组织默认 Issue 与 PR 模板。 |
| [`.github/workflows/hygiene-selfcheck.yml`](.github/workflows/hygiene-selfcheck.yml)、[`pr-assistant.yml`](.github/workflows/pr-assistant.yml) 与 [`stale.yml`](.github/workflows/stale.yml) | 零二进制门禁自检、零检出 PR 协助工作流与 60 天陈旧生命周期触发器。 |

---

## 2. 芯片移植规范与许可证隔离边界

- **成对芯片仓库规范**：`<厂商>-<芯片>-bsp`（`Apache-2.0` 用户态硬件适配层）与 `<厂商>-<芯片>-kernel`（`GPL-2.0-only` 纯源码内核与设备树）。
- **严禁跨仓复制契约**：芯片仓库禁止复制 [`PaeoniaOS/core`](https://github.com/PaeoniaOS/core)、[`PaeoniaOS/recovery`](https://github.com/PaeoniaOS/recovery)、[`PaeoniaOS/builder`](https://github.com/PaeoniaOS/builder) 或 [`PaeoniaOS/gki-sdk`](https://github.com/PaeoniaOS/gki-sdk) 中的通用组件。

---

## 3. 快速接入（新芯片仓配置与 DCO 签名）

```yaml
# 在新芯片仓库的 .github/workflows/ci.yml 中引用跨组织门禁：
jobs:
  hygiene:
    uses: PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main
```

```bash
# 本地提交时附带 DCO 1.1 签名：
git commit -s -m "feat(bsp): add board profile"
```

---

## 4. 相关仓库

- **官方设备文档**：[支持设备总览](https://paeoniaos.com/zh/devices/) 与 [Xiaomi 15S Pro（`dijun`）专题](https://paeoniaos.com/zh/devices/xiaomi-dijun)
- **双组织治理与设备索引**：[`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github) 与 [`PaeoniaOS/devices`](https://github.com/PaeoniaOS/devices)
- **现役玄戒 XRING O1 适配仓**：[`PaeoniaOS-Devices/xiaomi-xring-o1-bsp`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-bsp) 与 [`PaeoniaOS-Devices/xiaomi-xring-o1-kernel`](https://github.com/PaeoniaOS-Devices/xiaomi-xring-o1-kernel)

---

## 5. 开源许可证与合规

- 本仓库治理模板与社区规范文件遵循 [MIT License](LICENSE) 开源。
- **开源合规与贡献**：仅接收纯文本源码与配置（不含任何闭源固件或编译二进制），提交须附带 DCO 1.1 签名（`git commit -s`），详见 [`LEGAL.zh-CN.md`](https://github.com/PaeoniaOS/.github/blob/main/LEGAL.zh-CN.md) 与 [`CONTRIBUTING.zh-CN.md`](https://github.com/PaeoniaOS/.github/blob/main/CONTRIBUTING.zh-CN.md)。
- **项目定位与非官方声明**：PaeoniaOS 并非独立操作系统，而是将 HarmonyOS 与 OpenHarmony 移植到非原生硬件的独立开源项目，与各芯片及终端厂商无隶属或背书关系，文中品牌名称仅用于硬件兼容说明。
