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
