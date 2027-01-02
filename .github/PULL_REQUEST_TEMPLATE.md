## Summary

- **Target Subsystem**:
- **Verification**:

## Compliance Checklist

- [ ] **DCO 1.1 Signed-off**: Every commit includes a valid `Signed-off-by:` trailer (`git commit -s`).
- [ ] **Zero Proprietary Blobs**: No `.so`, `.ko`, `.img`, `.erofs`, `.hap`, `.apk`, `.ta`, `.bin`, `.fw`, `.dtb`, `.dtbo`, `.aml`, `.ttf`, `.otf`, or `.sdf` files added.
- [ ] **Zero Device PII & Private Keys**: No SN/IMEI/MAC, private keys, or personal `/home/<user>/` workstation paths.
- [ ] **License Boundary Respected**: `Apache-2.0` / `MIT` userland vs `GPL-2.0-only` kernel boundary (`Linux-syscall-note`) and SPDX headers verified.

## Documentation & Cross-Repo Sync Checklist / 文档与跨仓同步检查

- [ ] **In-Repo Bilingual READMEs (`README.md` / `README.zh-CN.md`)**: Updated if interfaces, CLI options, directory layout, or build commands changed (本仓改接口、CLI、目录或构建命令已同步双语 README；无影响注明 N/A).
- [ ] **Official Docs (`PaeoniaOS/docs`)**: Updated bilingual device/guide pages and `docs/public/llms.txt` when milestones, capabilities, or stage status changed (跨仓里程碑、新能力或阶段变化已联动官网双语页与 `llms.txt`；或注明 N/A).
- [ ] **Flagship Manifests & Matrix (`PaeoniaOS/PaeoniaOS`, `PaeoniaOS/devices`)**: Synced `manifests/devices.toml`, `README*.md`, `PORTING-MATRIX*.md`, and org `profile/README*.md` where applicable (已同步旗舰清单、移植矩阵与组织主页；或注明 N/A).
- [ ] **Sibling Cross-Links & Zero Private 404s**: Updated sibling public repo links and kept private repos (`*-overlay`, `*-firmware`, `*-dev`, `qualcomm-common`) in inline code only (已同步兄弟公开仓互链，私有仓仅行内代码、零 404 外链).
- [ ] **Draft Discipline**: Kept PR as `Draft` until local verification and required documentation sync are complete (未完成自测与文档同步前保持 `Draft` PR，完成后再转 Ready).
