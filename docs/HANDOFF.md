# WiFi bring-up 长任务接力交接件

## 【主线状态】（2026-12-02 00:15）【WiFi 长线正式放弃 — 终态】
**终态**：keepon-gated 受控实验唯一 boot 判 **FAIL**（§9.133）——修好 PAS poison（lease release uncertain=0）后，ADSP 暴露更深阻塞：自己的 aop(on=1) 发包超时 -57（L1386-1389）毒化 AOP gate → `phase=aop-on error=-115 ready=0`（L1401）→ pump 未执行 → ctrl 全0。按评审 §9.129 与用户"解决不了就放弃"许可，**不追加 boot、WiFi 长线正式放弃**。资产全留档（5 远端分支、镜像、判据脚本、§9.x 文档）。设备 reboot 回 iOS 桌面。
**目标**：修 Redmi K30i WiFi。当前节点 = **FAIL 收敛，不再 boot**。
- **最后实验（§9.103）**：args-safe 镜像 boot-geometry-final.img（sha 37606cca，stage1=2+mpss-online=2，args 1018B）唯一 boot，设备稳定进 kernel。几何前移在 PAS cmd6 拿到 mpss-glink-check err=0，但**有效 desc id=478 valid=1 ctrl=00000000 全0** → MPSS GLINK 链路从未建立。judge_geometry FAIL RC=1。按 §9.88/§9.93 判据 = 按 §9.43 正式关闭 WiFi 长线。
- **两大道工程问题已解**：① Bad Buffer Size 根因 = args 1042B 超 DarwinBoot 1024B 硬限（用户照片+DarwinBoot.c:616-619），args 不增长修复；② macOS runner 死锁用 Linux build + 父 revision signed media (PICASSO_COMPOSE_PARENT_OK=1) 绕行，run 46466694204 success 产出 kernel。
- **结论**：固件 wlanmdsp.mbn 在手且合规（§9.12），但 GLINK ctrl 全0 = 上游 GLINK/IPCRTR/WLFW(RFSA/PDR) 子系统 bring-up（数周级），当前条件集下收敛。
- **下一步推进 GO 三项完成（§9.121-9.122，12-01 21:55）**：评审 NEXT-STEPS-REVIEW.md 裁决 A14/A12/A13 GO、A9/A11 NO-GO。已交付 check-final-cmdline.py（注入后最终 args 白名单，base969/final997，manifest 三层分工）、check-release-privacy.py（真实发现 9 处 home 路径泄漏）、RELEASE-CHECKLIST.md（201行，逐项命令+rc+踩坑回填）。主 agent 逐份复核通过，修了 manifest 路径 Windows bug。按评审"做完即收口"不再发明任务；check_ios_reuse.py 仍 rc=1 是预期（A9/A11 未做）。
- **K90 三线经验利用已交付（§9.116-9.119，12-01 09:35）**：WiFi 阶段级不变量对照+判据（WLFW-STAGE-INVARIANTS-vs-K90.md / check_wlfw_stage_invariants.py，明禁逐条对齐 id）、iOS 工程纪律可借鉴清单（IOS26-EXPERIENCE-REUSE.md / check_ios_reuse.py）、MiniAMFI NO-GO 评估（MINIAMFI-FEASIBILITY.md / check_miniamfi_reuse.py）。全部纯离线、主 agent 逐份复核(py_compile/三态/零写)。均非重启 trigger、不重开 V2。
- **K90 线索裁决（§9.110-9.115，12-01 09:15）**：用户提供同血统 K90(SM8750) 跑 iOS26 WiFi 项目。四路一手核实：WiFi 真通(fetch apple.com HTTP200)、巨魔装的是离线解密 iOS IPA 非 APK(我们自己也没装出能登录微信，SE墙同在)。**最终评审 NO-GO 重启**：K90 走 PCIe/MHI 直连 WCN7850 绕开 MPSS GLINK，我们 picasso.dtb 中 pcie/mhi/ath12k/wcn7850 全 0 命中(WCN3990 SNOC/SMP2P)，物理不成立；唯一被当真增量的 Apple80211 iOS16.5 我们 11-22 已从同上游做成 BSD-2 规范并 CI 验证(RC=0)。四份报告存 v1-merged/，价值榨干，不改 FAIL 收敛。
- **全线路裁决（§9.108，12-01 07:45）**：REMAINING-PATHS-REVIEW.md 逐条盘全——WiFi/Q2 V2/B′抓包/上游/音频全卡在未满足门槛，当前无能立即实质推进的线路，诚实说法"当前没有，但门留着"。Q2 V2 零不可逆就绪预检**已完成**（§9.109：Q2-V2-READINESS.md + q2-wt/scripts/verify_q2_v2_readiness.py，self-test 18例/真实 29断言/INVALID fail-closed 全真跑通过，主 agent 独立复核一致；三产物可得 sha 已锁；全绿也不重开 V2）。注意：§9.106 我曾误判"音频与WiFi同墙"，已纠正（音频 11-22 已闭环可用、走 ADSP edge 与 WiFi MPSS edge 不同）。
- **交接资产收尾（§9.105，12-01 07:25）**：`GLINK-CTRL-ZERO-ROOTCAUSE.md`（ctrl 语义/所有权/全0根因/上游缺口，164行）；本地 commit 96ec7111 修正 PicassoGlinkProbe.h 写反的所有权注释 + 给 picasso-mpss-qrtr-host.cpp 加"全0 ctrl→sendReady=1 几何假阳性"回归锁（zig -Werror 编译 RC=0、4 case 全过、变异测试 RC=1 验证有效）。未 push、不改 FAIL、不 boot。
- **资产全留档**：远端 4 分支（rail-name-fix/aop-keepon/pil-geometry/linux-bypass）、固件、判据脚本、§9.x 文档、WIFI-CLOSEOUT-PLAN.md。重启 trigger：真机 discovery node/port + live RFSA/PDR 或本质不同新方案。

## 【本session】（2026-11-30 晚）
- 用户"进 fastboot 了"→ 双 arg boot（§9.85）：PAS 全成功但 cleanup aop(false) -57 掉线，INVALID。评审裁决跳过 2b 线、转 aop-keepon 新实验（§9.88）。
- 多 agent 并行：方案评审/fresh-eyes/后处理脚本/判据脚本/BDF 选型/证据矩阵/CI 诊断，共 7 个 agent。fresh-eyes 1 P1+3 P2 全修。
- **两个 API push 严重 bug**（§9.89）：全文件 CRLF 转换把 workflow 的 `--output` 续行弄丢（CI step4 失败）；手工过滤 tree type=='blob' 丢了 11 个子目录（残缺 commit）。已用 base_tree 增量 + 定点插入修复，最终 tip f680c7b6 完整（20 条目、4 workflow、workflow blob 权威核对）。
- 下载优化：默认代理 <PROXY_PORT> 仅 21KB/s → 用户 <PROXY_PORT> 代理 96KB/s → 12 段并行 94 秒下完 62MB（§本次）。
- 离线成果：WIFI-EVIDENCE-MATRIX.md（有效 desc ctrl 历史恒 0、发现判据假阳性）、WLAN-BDF-SELECTION.md（WCN3990/ath10k、BDF 选型算法、离线到极限）、AOP-KEEPON-EXECUTION-SOP.md（执行 SOP）。

## 下一步（唯一）
1. 请用户进 fastboot → 回"进 fastboot 了"。
2. 先起 recorder：`cd /c/Users/Administrator/WorkBuddy/2026-11-08-19-26-16/k30i-ios && python3 console_recorder.py --dir <WORKSPACE>/backup/versions/aop-keepon-f680c7b6/capture --expect-session-within 180 --reprobe 5 --rescan 2`（必须看到 `===== PORT OPEN ... <USB_SERIAL_DEV> (cdcraw) =====` 才 boot）。
3. 唯一一次 `fastboot boot boot-keepon-final.img`（绝不 flash），RC=0。
4. 等 SESSION_CAPTURED → `python3 out/judge_keepon.py <log>` 判读。PASS→另评审；FAIL→按 §9.43 关闭 WiFi 长线；INVALID→停不重试。

## 规则（用户原话）
- "目标就是修复 WiFi" / "直接走评审，让专业开发评审判断" / "需要进入 fastboot 再找我" / "全部发力 启用多个agent 多线同步 必须快"。
- 绝不 flash、只 fastboot boot；判据写进脚本真跑；结论必须有证据；不猜值当结论。
