# WiFi 长线终态声明（2026-12-02）

## 结论
Redmi K30i（picasso / SM7250）XNU/iOS 16 移植的 WiFi 长线，经两次受控真机实验后**正式收敛**：当前条件集下无法打通，不再追加 boot。

## 两次决定性实验
1. **2026-12-01 01:05 几何前移**：args-safe 镜像（stage1=2 + mpss-online=2，1018 B）成功进 kernel，PIL 全成功（partsLoaded=30 / authenticated=1）。在 PAS cmd6 打印 MPSS GLINK 几何：有效 desc id=478/valid=1/ptrValid=1/stable=1 的 ctrl 四元组全 0；SMP2P item435 valid=0；WLFW/QRTR 零上线。判 FAIL。
2. **2026-12-02 00:08 keepon-gated**：修复了实验 1 暴露的门控 bug（pump 需要 mpss-online=1 而实验 1 用了 =2），把 pump+geometry+keepon 编码为 mpss-online=3（仍 1018 B）。结果：PAS poison 确实修好（lease release uncertain=0，ADSP phase 从 lease 前进到 aop-on），但暴露更深一层——ADSP 自己的 aop(on=1) 发包超时 -57（now 超 deadline 约 200 ms），毒化 AOP gate，ADSP 停在 phase=aop-on error=-115 ready=0。pump 寄生 ADSP 20ms loop 故未执行，ctrl 仍全 0。判 FAIL。

## 根因链（两轮闭环）
WiFi cleanup 的 aop(false) 返回 -57 → uncertain → PAS gate poisoned → ADSP picasso_pas_acquire 返回 -115 → ADSP stopped → pump（寄生 ADSP service loop）永不执行 → GLINK ctrl 全 0 只是下游结果。修掉 PAS 层后暴露 AOP 层同类超时问题——不是单一参数可解。

## 重启 trigger（门留着）
固件不是瓶颈（wlanmdsp.mbn 来自设备自身只读 dump，来源闭环）。重启需满足以下之一：
- 真机 WLFW discovery 的 node/port/service 运行时标识；
- live RFSA/RMTFS/PDR 观测；
- 本质不同且物理可行的新方案（例如针对 AOP/QMP load_state 超时的独立修复）。
三者任一出现才按已验证骨架重启，不重写。

## 复用资产
- 远端代码分支（UniXNU-picasso）：rail-name-fix、aop-keepon、pil-geometry、linux-bypass、keepon-gated（终态 6c80b402）。
- 判据/后处理脚本与完整 §9.x 记录见 docs/BRINGUP_STATE.md、docs/HANDOFF.md。
- 同血统参考项目（K90/SM8750 PCIe 路线）与同型号 K30 项目均无 WiFi 实现可借鉴，见相关调研文档。

> 一句话：不是"WiFi 永远不可能"，而是当前条件集下收敛；门留着，等的是新证据，不是再碰运气。
