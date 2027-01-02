[English](TEAM-GOVERNANCE.md) | **简体中文**

# PaeoniaOS-Devices 芯片移植团队治理规范

## 1. 2+2 标准仓库体系与跨代共享仓

`PaeoniaOS-Devices` 下的每个芯片平台与具体在研机型统一采用全小写 `kebab-case` 的 **2+2 标准仓库体系**：

| 层级与命名规则 | 可见性与许可证 | 职责范围 |
| :--- | :--- | :--- |
| `<芯片厂商>-<芯片>-bsp` | 公开或私有孵化（`Apache-2.0`） | 同芯片共享用户态硬件适配（`common/`）与同芯通用板级档案（`profiles/<品牌>/<代号>/`）。 |
| `<芯片厂商>-<芯片>-kernel` | 公开或私有孵化（`GPL-2.0-only`） | 纯源码 Linux 内核补丁栈（`patches/`）、设备树或 ACPI 源码（`dts/` 或 `overlays/`）以及树外内核模块 C 源码（`modules/`）。 |
| `<品牌>-<代号>-overlay` | 公开或私有孵化（`Apache-2.0`） | 每台具体机型标配的独立板级覆盖仓（启动与挂载覆写、板级脚本、产品配置与 `HARDWARE*.md`）。 |
| `<品牌>-<代号>-firmware` | **永久私有（`Private`）**（无开源许可） | 每台具体机型标配的闭源厂商固件隔离仓（`SHA256SUMS`、提取清单、BYOF 暂存）。**永久保持私有，严禁翻公。** |
| `<芯片厂商>-common`（如 `qualcomm-common`） | 私有孵化（`Apache-2.0`） | 同芯片厂商跨代共享的用户态公共模块（`qrtr-glink`、`audio-spf`、`fastrpc`、`wcn-connectivity`），由该厂商各芯片团队（如 `team-qualcomm-sdm660`/`sm8250`/`sm8550`/`sm8750`/`sm8850`）共同 `maintain`。 |

### 现役芯片团队与在研名录

`PaeoniaOS-Devices` 按芯片平台统筹各维护团队覆盖全部确认在研机型（实时芯片数、机型数、完整四件套链接与阶段以 [`PaeoniaOS/devices/catalog/devices.json`](https://github.com/PaeoniaOS/devices/blob/main/catalog/devices.json) 与派生花名册 [`PORTING-MATRIX.zh-CN.md`](https://github.com/PaeoniaOS/devices/blob/main/PORTING-MATRIX.zh-CN.md) 为唯一权威源）：

- `team-xiaomi-xring-o1`：小米玄戒 `XRING O1`（`dijun`、`jinghu` 与 `@ChaYeWuu` 维护的小米平板 7S Pro 12.5 `violin`）
- `team-hisilicon-charlotte`：海思麒麟 `Kirin 9000C`（`qingyun-l420x`）
- `team-qualcomm-sm8850`：高通骁龙 `SM8850`（`opd2513`、`aap-an00`，联合维护 `qualcomm-common`）
- `team-qualcomm-sm8750`：高通骁龙 `SM8750`（骁龙 8 至尊版，小米 15 `dada`，联合维护 `qualcomm-common`）
- `team-qualcomm-sm8550`：高通骁龙 `SM8550`（`sheng`，联合维护 `qualcomm-common`）
- `team-qualcomm-sm8250`：高通骁龙 `SM8250` / `SM8250-AC`（`dby-w09`、`elish`，联合维护 `qualcomm-common`）
- `team-qualcomm-sdm660`：高通骁龙 `SDM660`（`r11s`，联合维护 `qualcomm-common`）
- `team-mediatek-mt6891`：联发科天玑 `MT6891`（天玑 1100，红米 Note 10 Pro 5G `chopin`）
- `team-mediatek-mt6855`：联发科天玑 `MT6855`（`cancunf`）
- `team-mediatek-mt5895`：联发科 `MT5895`（小米电视大师 77 英寸 OLED `tschick`，Stage 0）
- `team-apple-a9`：Apple `A9`（`S8000` / `S8003`，统一 `snowcastle` 覆盖 iPhone 6s / 6s Plus）

跨多家芯片厂商复用的公共模块归口主组织共享池：[`PaeoniaOS/ohos-kernel-drivers`](https://github.com/PaeoniaOS/ohos-kernel-drivers)（`GPL-2.0-only`）、[`PaeoniaOS/mesa-ohos`](https://github.com/PaeoniaOS/mesa-ohos)（`MIT`）、[`PaeoniaOS/builder`](https://github.com/PaeoniaOS/builder)（`Apache-2.0`）与 [`PaeoniaOS/core`](https://github.com/PaeoniaOS/core)（`Apache-2.0`）。开发跨芯片公共模块前，建议先提交极简 [跨芯片公共模块认领防撞卡](https://github.com/PaeoniaOS/.github/issues/new?template=shared_module_rfc.yml) 避免撞车。

## 2. 四类仓库命名与零束缚私仓开发规范

PaeoniaOS 维持现有三组织架构（`PaeoniaOS`、`PaeoniaOS-Devices`、`KiLiminal-Lab`），不另扩第 4 组织；公私边界由仓库后缀定性，并由 [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github/blob/main/.github/workflows/reusable-hygiene-gate.yml) 通用 CI 防误公开保险丝自动硬锁校验：

1. **`<品牌>-<代号>-firmware`（永久私有闭源固件隔离仓）**：永久保持 `Private`，用于存放闭源提取固件与暂存清单，无开源 `LICENSE`，由 CI 防误公开保险丝硬锁严禁公开。如需公开纯开源零二进制的固件解析或校验工具链，统一命名 `*-fw-tools`，严禁占用 `-firmware` 后缀。
2. **`<厂商>-<芯片>-{bsp,kernel}`、`<品牌>-<代号>-overlay` 与 `<厂商>-common`（孵化期标准名私仓）**：开发孵化期一律保持 `Private` + `incubation_mode: true`，享受零 `Public` 约束：直接在该私仓内使用 Git 分支与本地 `git worktree` 并行开发，不重复建立 `-dev` 仓；成熟达 Stage 3 后，仅将洗净的零历史包袱快照导出至 `Public` 并关闭 `incubation_mode`。
3. **`*-dev` 与 `*-private` 后缀（按需开启的永久私有调试仓）**：永久保持 `Private`，同样由 CI 防误公开保险丝硬锁禁公开。`*-dev` 仅在某标准名仓库已对外 `Public`、而团队确需多人远程协同推送不可公开的未脱敏或逆向调试代码时按需开启（因 GitHub 同一 `Public` 仓内的所有分支均全网可见）。
4. **`*-fw-tools`（纯开源零二进制固件工具链公仓）**：专用于对外公开纯开源、零闭源二进制的固件解析、校验与 BYOF 辅助脚本（`Apache-2.0` 或 `MIT`），与永久私有的 `*-firmware` 隔离仓彻底分轨。

## 3. 全员私仓透明互读与分权写权限

- **组织内全员只读透明互看（`PaeoniaOS-Devices/team-all-porters`）**：所有活跃设备移植成员统一纳入封闭团队 `team-all-porters`，对 `PaeoniaOS-Devices` 下**全部活跃私有仓库**（含 `*-bsp`、`*-kernel`、`*-overlay`、`*-common`、`*-dev` 与 `*-firmware`）授予 `triage` 只读互看与协作权，方便跨芯片交叉参考与排错。
- **写权限严格按芯片团队隔离**：`maintain` 写权限仅授予对应芯片专属团队（`@PaeoniaOS-Devices/team-<芯片厂商>-<芯片>`）与组织 Owner（`@Hi-Jiajun`、`@ljlVink`）；跨代共享仓 `<厂商>-common` 向该厂商全部参与芯片团队联合授 `maintain`。
- **单人精准 `CODEOWNERS` 审阅路由（防全员邮件轰炸红线）**：`PaeoniaOS-Devices` 全组织所有仓库的 `.github/CODEOWNERS` 统一采用**单人精准归属**策略（严禁写入 `@PaeoniaOS-Devices/team-*` 团队自动群发）。单机型 `*-overlay`/`*-firmware` 仓与单机主独占芯片 `*-bsp`/`*-kernel` 仓归口唯一主责人（`* @<Owner>`）；多机型共享芯片 `*-bsp`/`*-kernel` 仓默认 `* @Hi-Jiajun`，并按机型子目录（`/profiles/<品牌>/<代号>/`、`/dts/<品牌>/<代号>/`、`/overlays/<代号>*`）精准归属各自机主；跨代共享仓 `<厂商>-common` 默认 `* @Hi-Jiajun`。各芯片团队完整保留 `maintain` 写权限，需要协同审阅时按需手动 `@` 请审，杜绝全员自动邮件轰炸。
- **永久私有后缀红线**：所有 `*-firmware`、`*-dev` 与 `*-private` 仓库必须**永久保持 `Private`**，严禁在任何情况下点击 `Make Public`（CI 保险丝自动硬拦截）。

## 4. 并列支持两类开发集成流派

`PaeoniaOS-Devices` 并列兼容以下两种工程流派，不强制统一成单一目录习惯：

1. **原生 OHOS `BUILD.gn` 软链流派**：通过装配脚本将 `<芯片厂商>-<芯片>-bsp` 与 `<品牌>-<代号>-overlay` 直接软链映射到 OpenHarmony 源码树中，无需改动上游 `BUILD.gn` 与 `bundle.json`。
2. **路线 B（本地 BYOF）覆层流派**：以纯文本板级覆层配置和声明式清单驱动本地自有原厂固件提取与合成（GitHub 远端闭源二进制恒为 `0` 字节）。

## 5. 孵化期轻量 CI、防误公开保险丝与毕业干净导出

1. **CI 防误公开保险丝（硬锁）**：`PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main` 首个步骤自动校验仓库可见性，一旦任意 `Public` 仓库匹配永久私有后缀（`-firmware`、`-dev`、`-private`，大小写不敏感）或仍开启 `incubation_mode: true`，立即报错并 `exit 1` 阻断。
2. **私有孵化轻量模式（`incubation_mode: true`）**：私有源码孵化仓（`*-bsp`、`*-kernel`、`*-overlay`、`<厂商>-common`）在调用 `PaeoniaOS/.github/.github/workflows/reusable-hygiene-gate.yml@main` 时显式传入 `with: { incubation_mode: true }`。该模式继续硬拦截明文私钥、私域敏感词、断链软链与非 UTF-8 文件，同时将宿主机路径、缺失 DCO、图片位置与草稿期非私钥二进制文件降级为 `::warning::` 非阻断提醒，降低早期调试摩擦。
3. **毕业公开标准流程**：严禁对包含过闭源二进制提交历史的私有仓直接点击 `Make Public`。所有仓库毕业转公开前，必须走**零二进制干净历史脱敏导出**，切换并通过严格公仓模式（`incubation_mode: false`），开启 `main` 分支保护，并在 [`PaeoniaOS/devices`](https://github.com/PaeoniaOS/devices) 提交校验通过的机型档案。

## 6. 尊重原作者自治与原始署名

- **绝不越俎代庖搬运外部代码**：组织管理员仅初始化干净合规的空骨架仓库；是否以及何时从个人仓库或外部社区仓库（如 `Qcom-OpenHarmony`）迁入业务代码，完全由各维护者自主决定并自主提交，完整保留原作者 Git 署名与提交历史。
- **严禁跨仓复制契约**：设备分组织下的仓库**严禁拷贝** `PaeoniaOS/core`、`PaeoniaOS/recovery`、`PaeoniaOS/builder`、`PaeoniaOS/gki-sdk`、`PaeoniaOS/ohos-kernel-drivers` 或 `PaeoniaOS/mesa-ohos` 中的跨芯片通用模块，统一通过 `device.yaml` 版本声明与文档链接引用。

## 7. 新芯片团队与新机型入驻流程

1. 在主组织 [`PaeoniaOS/.github`](https://github.com/PaeoniaOS/.github/issues) 提交 **New Device / Silicon Intake** Issue，附带 Stage 0 或 Stage 1 实测记录。
2. 组织 Owner 按 2+2 规范补齐对应芯片双仓与机型 `{overlay,firmware}` 仓库，向 `PaeoniaOS-Devices/team-<芯片厂商>-<芯片>` 授予 `maintain`，为全部私仓绑定 `PaeoniaOS-Devices/team-all-porters`（`triage`），并按单人精准归属规范配置 `.github/CODEOWNERS`（单机或独芯仓归口唯一主责人，多机共享芯片仓默认 `* @Hi-Jiajun` 加机型子目录归属，严禁写入组织团队 `PaeoniaOS-Devices/team-*`）。
3. 在 [`PaeoniaOS/devices/PORTING-MATRIX.zh-CN.md`](https://github.com/PaeoniaOS/devices/blob/main/PORTING-MATRIX.zh-CN.md) 登记在研花名册，并在就绪后提交 `devices/<厂商>/<代号>/` 机型档案。
