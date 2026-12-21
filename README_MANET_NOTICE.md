# uefi-manet 骨架声明

本仓 = uefi-zorn @ 434f827（Redmi K80）的**原样副本**，作为 Redmi K70 Pro（manet）的 UEFI 板级包起点。

**暂不内部改名**：`Platforms/Xiaomi/zornPkg/`、`Resources/Configs/zorn.toml`、`scripts/*zorn*` 被
UniXNU-manet/board.toml 的 [firmware] 段按原路径引用（dsc/fd/config），改名会断构建链。
待首次 UEFI 点亮、按 K70 Pro 板级实际（面板时序、PMIC、触控供电）做完第一轮 patch 后，
再统一 zorn→manet 重命名并同步 board.toml。

K70 Pro 与 K80 的已知固件差异待验证：
- 面板：K70 Pro 华星 C8 2K（K80 面板型号待查）→ 显示初始化时序/背光参数可能不同
- 触控供电：触控 IC 不同则 FT3683 的 power/clock handoff 需要替换
- 充电：120W 双澎湃 P2 vs 90W → UEFI 充电相关 DXE 可能要摘除或适配（参考 shennong bringup v4 摘除电源链的先例）
