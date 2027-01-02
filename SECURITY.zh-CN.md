[English](SECURITY.md) | **简体中文**

# 安全与漏洞披露策略

## 安全边界与硬件 `Fail-Closed` 承诺

PaeoniaOS 保持内核内存安全防护（`KCFI`、`PAC/BTI`、`PAN`）、强制访问控制（Day-0 直接强控或双段式 `SELinux Enforcing=1`，且 `neverallow == 0`），以及生物识别与密钥库的硬件级 `Fail-Closed` 语义（当底层硬件可信校验不可用时安全拒绝，绝不伪造认证令牌）。

## 报告安全漏洞

如在 `PaeoniaOS` 或 `PaeoniaOS-Devices` 开源代码中发现安全漏洞（例如 IPC 边界校验缺陷、打包工具路径穿越、SELinux 策略回退或意外隐私泄漏），请通过受影响仓库的 **GitHub Private Vulnerability Reporting（私密漏洞报告）** 提交。
