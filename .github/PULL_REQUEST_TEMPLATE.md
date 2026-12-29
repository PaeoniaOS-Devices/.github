## Summary

- **Target Device / SoC**:
- **Target Subsystem**:
- **Verification**:

## Device / Silicon PR Checklist

- [ ] **DCO 1.1 Signed-off**: Every commit includes a valid `Signed-off-by:` trailer (`git commit -s`).
- [ ] **Zero Proprietary Blobs**: No `.so`, `.ko`, `.img`, `.erofs`, `.hap`, `.apk`, `.ta`, `.bin`, `.fw`, `.dtb`, `.dtbo`, `.aml`, `.ttf`, `.otf`, or `.sdf` files.
- [ ] **Zero Device PII & Private Keys**: No SN/IMEI/MAC, private keys, or personal `/home/<user>/` workstation paths.
- [ ] **Zero Duplication**: Shared cross-silicon code lives in `PaeoniaOS/core` / `PaeoniaOS/recovery` / `PaeoniaOS/builder`, not copied here.
- [ ] **Critical Partition Safety**: Where applicable, modem and hardware calibration partitions remain mounted `ro,norecovery`.

## Documentation & 6-Point Device Release Sync Checklist / 文档与设备仓 6 项联动收口清单

- [ ] **In-Repo Bilingual READMEs (`README.md` / `README.zh-CN.md`)**: Synced for interface, build command, profile, or directory changes (本仓接口、构建命令或目录改动已同步双语 README；无变更注明 N/A).
- [ ] **1. Official Site (`PaeoniaOS/docs`)**: Updated bilingual device page, device summary table, and `docs/public/llms.txt` (已同步官网双语机型页、设备总表与 `llms.txt`；或注明 N/A).
- [ ] **2. Flagship Hub (`PaeoniaOS/PaeoniaOS`)**: Synced `manifests/devices.toml` and bilingual `README*.md` (已同步旗舰仓 `manifests/devices.toml` 与双语 `README*.md`；或注明 N/A).
- [ ] **3. Device Registry (`PaeoniaOS/devices`)**: Synced `PORTING-MATRIX*.md` and `devices/<vendor>/<codename>/device.yaml` (已同步 `PORTING-MATRIX*.md` 与 `device.yaml`；或注明 N/A).
- [ ] **4. Organization Profile (`PaeoniaOS-Devices/.github`)**: Updated `profile/README*.md` when device stage or public repo topology changed (已同步 `PaeoniaOS-Devices` 组织主页；或注明 N/A).
- [ ] **5. Sibling Public `*-bsp` / `*-kernel` Cross-Links**: Aligned cross-links and removed transitional "pending merge" wording (已同步兄弟公开仓 `*-bsp` / `*-kernel` 互链并消除“待合入”过渡词；或注明 N/A).
- [ ] **6. Private Repo Hygiene & Draft Discipline**: Private repos (`*-overlay`, `*-firmware`, `*-dev`, `qualcomm-common`) are inline code only with zero 404 external links and zero proprietary binaries; PR stayed `Draft` until self-test and doc sync finished (私有仓仅行内代码、零 404 外链与零闭源二进制；未自测与同步文档前保持 `Draft` PR).
