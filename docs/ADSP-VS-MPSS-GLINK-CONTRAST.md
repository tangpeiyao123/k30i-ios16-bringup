# ADSP vs MPSS GLINK/QRTR 双链路一手对照 —— "MPSS 到底缺什么"

任务来源：team-lead 派单（general-purpose-3），2026-12-01。性质：**只读研究**，不 boot、不改生产代码、不碰设备、不联系用户。

一手证据约定：
- `LOG:行号` = `<WORKSPACE>/backup/versions/pil-geometry-81126648/capture/console-20261201-010509.log`（§9.103 判定日志，13193 行）
- `P2B:行号` = `<WORKSPACE>/backup/versions/p2b-6772bc31/capture2/console-20261130-073447.log`（ADSP QRTR 成功的历史日志）
- `WT:文件:行号` = `<WORKSPACE>/gpu/pil-geometry-wt/`（pil-geometry 镜像对应工作树，`git status` 干净；commit 96ec7111）
- `STATE:行号` = `<WORKSPACE>/backup/versions/v1-merged/BRINGUP_STATE.md`

---

## 0. 先纠正派单前提（重要，否则整篇对照会错）

派单说"同一次 boot 日志里 ADSP QRTR 是通的（`hello=1/1 peer=5 received=19 data=7`）"。**在 §9.103 的判定日志里这是错的**：

- `LOG:1288`：`PICASSO_ADSP qrtr snapshot hello=0/0 peer=0 received=0 ... data=0 ...` —— 本次 boot ADSP QRTR 也全 0。
- `LOG:1281`：`PICASSO_ADSP glink snapshot negotiated=0 ... commands=0 tx=0 rx=0 ... channel=0 data=0` —— ADSP GLINK 也未协商。
- `LOG:1290`：`PICASSO_ADSP boot stage=stopped phase=lease error=-115 authenticated=0 ready=0 quarantined=1` —— ADSP 自己都没到 ready。

派单引用的那行确实存在，但**属于另一份历史日志**：`STATE:1037` 写"line 1531/3269 `PICASSO_ADSP qrtr snapshot hello=1/1 peer=5 received=19 data=7`"，对应 `P2B:1531` 与 `P2B:3269`。全仓库另有 30+ 份历史日志有同一行（`<WORKSPACE>/backup/fix-rail-name/console-fix.log:2028`、`versions/v1-merged/console-v1-direct.log:1488/3216` 等，Grep 实证）。

**所以成立的对照是"跨 boot 对照"，不是"单次 boot 内 ADSP 通 vs MPSS 不通"**。这个区别是本文最关键的一手发现之一（见 §4）。

---

## 1. ADSP 成功链路完整时间线（P2B 历史日志，QRTR 真上线）

| 步骤 | 行号 | 原文摘抄（一手） |
|---|---|---|
| PAS 固件源 | P2B:1127 | `firmware source=modem lun=4 ... partition_bytes=335544320 error=0 ... authenticated=0` |
| load-plan | P2B:1128 | `firmware stage=load-plan error=0 phase=planned ... count=32 entry=89200000 ... image=21500076` |
| 镜像校验 | P2B:1129 | `firmware validated=1 pas=1 carveout=89200000+2800000 pending=power-mailbox-pas` |
| AOP 握手 | P2B:1130-1131 | `aop stage=handshake state=3 open=1 magic=4d41494c ...` → `aop stage=close state=0 released=1` |
| RPMH rails | P2B:1132-1138 | `rpmh resource=lcx.lvl/lmx.lvl/xo.lvl ... error=0` → `stage=plan pending=pas-lifecycle` |
| **SMP2P 准备** | P2B:1139 | `PICASSO_ADSP smp2p stage=prepare error=0 created=1 partition=1cf000/30000 out=1cf030/154 owner=0 irq=0` |
| **SMEM 布局** | P2B:1140 | `PICASSO_ADSP smem phase=layout-ok entry=4294967295/14 offset=0 size=1000 flags=3 ... base=0000000080900000 items=623` |
| **GLINK 准备** | P2B:1142 | `PICASSO_ADSP glink stage=prepared descriptor=1cf198/20 tx=1cf1c8/4000 remote_pid=2` |
| AOP load_state | P2B:1241 | `aop stage=load_state image=adsp on=1 state=3 consumed=1` |
| PAS cmd1/2 | P2B:1245-1248 | `pas command=1 error=0` / `pas command=2 address=89200000 bytes=2800000 error=0` |
| 加载完成 + AUTH | P2B:1283-1285 | `firmware stage=loaded segments=32` → `pas command=5 error=0` |
| **ready 锚点** | P2B:1286-1287 | `boot event value=6 changed=6 ready=1 handover=1` → `boot stage=ready authenticated=1 ready=1 handover=1` |
| snapshot 初态 | P2B:1288-1289 | `boot snapshot ... glink_error=0 fifo=0/0/0/8`；`glink snapshot negotiated=0 ... commands=0` |
| **发 VERSION** | P2B:1298 | `PICASSO_ADSP glink stage=version-sent version=1 features=0 signal=3/0` |
| power/handover | P2B:1300-1301 | `boot stage=power-retained` → `boot stage=handover proxy_released=0 xo_floor=3 authenticated=1` |
| **GLINK 协商完成** | P2B:1302 | `PICASSO_ADSP glink stage=negotiated version=1 features=0 rx_bytes=16384 channel_open=0` |
| 通道枚举 | P2B:1303-1306 | `channel=apr_audio_svc local=1 remote=4`、`fastrpcglink-apps-dsp local=3 remote=1`、`IPCRTR local=2 remote=2`、`LOOPBACK_CTL_LPASS supported=0` |
| OPEN 发出 | P2B:1307-1310 | 三通道 `open_sent=1 ack_sent=1 up=0` |
| **首个通道 up** | P2B:1311 | `glink channel=apr_audio_svc ... open_ack=1 up=1` |
| IPCRTR up | P2B:1333 | `glink channel=IPCRTR local=2 remote=2 ... open_ack=1 up=1` |
| intent 收发 | P2B:1315-1334 | `glink intents frames=7...117 offers=... cached=... replaced=... fault=0` |
| **QRTR HELLO 单向** | P2B:1347 | `qrtr hello=1/0 peer=0 ... intents=9/1` |
| **QRTR HELLO 双向** | P2B:1357 | `qrtr hello=1/1 peer=5 received=3 type=4 services=2 last=42/4a01/5/3` |
| 服务上线 | P2B:1532-1542 | `qrtr service=301/42/1004/2b/f/190/33/18 ... node=5 port=...`（11 条） |
| 终态快照 | P2B:1511 / 1531 | `glink snapshot negotiated=1 ... commands=1771 tx=3888 rx=9120 apr_up=1`；`qrtr snapshot hello=1/1 peer=5 received=19 ... data=7` |

结论：**GLINK transport 机制在这台机器/这个内核上确实可用**，且有 30+ 份日志可复现（§0）。

---

## 2. MPSS 同样步骤逐行对照（§9.103 判定日志）

| 步骤 | 行号 | 原文摘抄（一手） | 对照 ADSP |
|---|---|---|---|
| SMEM 分区 | LOG:712 | `PICASSO_WLAN smem error=0 partition=fb000 size=7c000 free=20..7c000 radio_started=0` | 对应 P2B:1140，分区存在 |
| SMP2P item | LOG:713-714 | `smp2p item=435 found=-2 parsed=-2 wlan=0`；`item=428 found=-2 ...` | ADSP 在 P2B:1139 `created=1`；MPSS 侧 wlan entry 未发布 |
| stage1 启动 | LOG:720-721 | `stage1 probe pas4 a0=0 a1=0 (read-only; PAS_IS_SUPPORTED)` | — |
| metadata | LOG:745 | `stage1 metadata staged bytes=9420 segments=33` | 对应 P2B:1128 count=32 |
| RPMH rails | LOG:748-750 | `rpmh resource=cx.lvl / mss.lvl error=0` | ADSP 用 lcx/lmx/xo（P2B:1133-1135），rail 集合不同 |
| AOP 握手 | LOG:838-850 | `aopdiag ... handshake-wait state=3` → `aop stage=load_state image=modem on=1 state=3 consumed=1` | 对应 P2B:1241 |
| PAS cmd1/2 | LOG:853-854 | `pas cmd=1 address=8bc18000 ... pas=4 error=0`；`cmd=2 address=8c000000 bytes=f800000 pas=4 error=0` | 对应 P2B:1245-1248 |
| 33 segments | LOG:855-1219 | `stage1 segment ph=2..33 ... staged=1` | 对应 P2B:1283 |
| PAS cmd5 | LOG:1220 | `pas cmd=5 address=0 bytes=0 pas=4 error=0 a0=0 a1=0` | 对应 P2B:1285 |
| **几何（非 transport）** | LOG:1269 | `mpss-glink-check part=0/1 err=0 cand=4 roles=2/1/1 descCount=2 validDesc=1 tx=480/16384 rx=611/4096 sendReady=1 kick=unknown` | ADSP 对应 P2B:1142 `glink stage=prepared ... remote_pid=2` |
| 有效 desc | LOG:1270 | `mpss-glink-desc n=0 id=478 off=fb030 size=32 stable=1 ptrValid=1 valid=1 ctrl=00000000/00000000/00000000/00000000` | ADSP 实际 ring 在 P2B:1511 有 `tx=3888 rx=9120` |
| 陷阱 desc | LOG:1271 | `n=1 id=605 ... valid=0 ctrl=00000001`（残留，非有效链路） | — |
| AOP off | LOG:1272-1279 | `aop diag ... send state=-57` → `aop exit on=0 error=-115` | — |
| **无 ready / -60** | LOG:1295-1296 | `diag=execute-exit rc=-60 phase=stopped`；`adapter ... partsLoaded=30 peerPolls=933 authenticated=1 ready=0 quarantined=1` | ADSP P2B:1287 `ready=1` |
| item435 全空 | LOG:1303-1319 | `diag-dump tag=priv item=435 ... valid=0`；16 个 entry 全 `name=................ value=00000000` | — |
| **MPSS GLINK 协议行 = 0** | 全日志 Grep | 无 `version-sent` / `negotiated` / `channel=... up=1` / `qrtr hello` 的 `PICASSO_WLAN` 行 | ADSP P2B:1298/1302/1311/1357 |

断点定位：**PAS 加载成功（partsLoaded=30 authenticated=1）→ 几何可见（desc 478/tx480/rx611）→ 但没有任何 GLINK VERSION/协商/通道/QMI 协议行**。

---

## 3. 源码路径差异：同一套 transport 代码，但接入方式不同

### 3.1 是同一套代码，参数化 edge（不是两套实现）

- `WT:package/PicassoGlink.h:18-23`：`struct PicassoGlinkTopology { remotePid; descId,txId,rxId; ipccKick; adoptExisting; }`，注释 `:19` 明确 `remote pid: 2 = ADSP, 1 = MPSS`。
- `WT:package/PicassoGlink.h:25-27`：`kPicassoGlinkAdspTopology = {2, 478, 479, 480, 0x00030000U, false}`。
- `WT:package/PicassoGlink.h:29-31`：`kPicassoGlinkMpssTopology = {1, 478, 480, 611, 0x00020000U, true}`。
- `WT:package/PicassoGlink.cpp:607-641`：`picasso_glink_prepare(io,s,audit,topo)` 按 `topo.adoptExisting` 走 `picasso_smem_prepare_glink_adopt(...)` 或 `picasso_smem_prepare_glink(...)`；无参重载 `:639-640` 默认 ADSP topology。
- `WT:package/PicassoGlink.cpp:642-753`：`picasso_glink_service()` 是完整状态机——`:648-650` 发 VERSION、`:672-680` 处理 VERSION/ACK、`:684-686` 分发 OPEN/intent、`:700-704` 推进 RX tail 并置 `ready=peerVersion&&peerAck`。

**MPSS edge 确实接入了这套代码**：
- `WT:package/PicassoSmp2pDevice.cpp:657-658`：`picasso_glink_prepare(b->io, &gMpssGlink, &adoptAudit, kPicassoGlinkMpssTopology)`。
- `WT:package/PicassoSmp2pDevice.cpp:679`：`(void)picasso_glink_service(b->io, &gMpssGlink, &kick, true)`；`:680` 用 `mpssGlinkKick` 踢 IPCC。

### 3.2 差异在门控与可观测性，不在 transport 实现

| 项 | ADSP edge | MPSS edge |
|---|---|---|
| service 调用点 | `PicassoSmp2pDevice.cpp:457-463` `serviceGlink()` 捕获 error；`:505` 主循环调用 | `PicassoSmp2pDevice.cpp:679` **`(void)` 丢弃返回值** |
| 状态日志 | `:508-510` `version-sent`；`:512-514` `negotiated`；`:516-523` `stage=stopped error=%d`；`:524-527` `channel=... up=` | 仅 `:683` 成功拿 node=2 时 `mpss-online live`、`:687` 超时 `mpss-online timeout`；**无 version/negotiated/channel 日志** |
| 启用条件 | 永久（ADSP boot 主流程） | `PicassoSmp2pDevice.cpp:643-645`：`PE_parse_boot_argn("sheng-wlan-mpss-online",...) && mpssOnline==1` |
| 挂载位置 | `picasso_adsp_boot` 20ms service loop | `PicassoSmp2pDevice.cpp:639-642` 注释：`reached solely from picasso_adsp_boot's 20 ms service loop after PAS AUTH + fresh ready` |
| 几何 probe | 无（直接真 transport） | `PicassoGlinkProbe.h:1-32` 明确"read-only / ZERO writes / never opens a channel / never picks a kick"；日志 `mpss-glink-check/desc` 由 `PicassoWlanStage1Adapter.cpp:636-653` 打印 |

### 3.3 一处源码级不一致（新发现，可证伪）

- `WT:package/PicassoWlanStage1Adapter.cpp:445-446` 注释：`sheng-wlan-mpss-online=2` means **"online pump + print geometry at PAS cmd6"**；`=1` keeps the old behavior。
- 但 `WT:package/PicassoSmp2pDevice.cpp:645` 的实际门控是 `mpssOnline==1`。`=2` 时 pump 块**不进入**。
- `WT:package/PicassoWlanStage1Adapter.cpp:449-450` 的实际动作是 `if (...==2) diagGeometryOnly(...)` —— 只读几何，无 pump。
- git 一手：`git blame -L 643,646 package/PicassoSmp2pDevice.cpp` → `==1` 门控来自 commit `6772bc31`（11-30 06:52）；`=2` 几何分支来自后续 commit `a86bdcdc`（"print MPSS GLINK geometry at PAS cmd6"），**未同步修改 pump 门控**。工作树 `git status` 干净，非陈旧副本。
- `STATE:1199`：§9.102 最终镜像 `boot-geometry-final.img`（sha 37606cca，即 §9.103 上机镜像）TRIGGER = `sheng-wlan-stage1=2 sheng-wlan-mpss-online=2`。
- `STATE:1172` 同段解释动机：为避开 DarwinBoot 1024B 硬限，把 geometry 开关编码进已有短 arg 的值，**原计划编码为 `=3` 并让内核解析 `==3` 开启 geometry**；实际落盘为 `=2`，且 pump 门控仍 `==1`。

**因此 §9.103 这次 boot 的 MPSS GLINK pump 是被 boot-arg 值关闭的**。日志交叉印证：全日志无任何 `PICASSO_WLAN mpss-online adopt ok / adopt exhausted / live / timeout` 行（这些 hook 在 `PicassoSmp2pDevice.cpp:665/673/683/687`，若 pump 运行必打印），只有 `mpss-glink-check/desc` 几何行（LOG:1269-1271、1297-1299）。

---

## 4. 根因判定："MPSS 到底缺什么"

把两次 boot 放在一起看，结论比 §9.103 更精确：

| boot | boot-arg | stage1 / MPSS PIL | MPSS GLINK pump | 结果 |
|---|---|---|---|---|
| p2b（11-30 07:35） | `mpss-online=1`（有 pump，无 stage1） | 缺 stage1 → MPSS 未加载，分区不存在 | pump 跑了 → `adopt error=-2 fail-stop` | `STATE:1035`：`P2B:1299 PICASSO_WLAN mpss-online adopt error=-2 fail-stop`；ADSP 反而 ready + QRTR 成功（P2B:1287/1531） |
| pil-geometry（12-01 01:05，§9.103） | `mpss-online=2`（有 stage1，无 pump） | stage1 成功 → `partsLoaded=30 authenticated=1`（LOG:1296），几何可见（LOG:1269-1270） | **pump 未启用**（门控 `==1`） | `ctrl` 全 0（LOG:1270/1298）是"APPS 从未发 VERSION"的必然结果 |

**两次 boot 从未同时满足"MPSS 已加载 + pump 已启用"这个最基础的组合。** 这就是本次对照挖出的最强一手结论。

分层回答 team-lead 的问题：

1. **是同一套 transport 代码吗？** 是。`PicassoGlink.cpp:607-753` 一套状态机，topology 参数区分 ADSP(0,2)/MPSS(0,1)；MPSS 的 prepare + service 都已接线（`PicassoSmp2pDevice.cpp:657-658/679`）。**不缺 GLINK 实现**。
2. **为什么 ADSP 能起、MPSS 不能？** 不是 SMEM partition 不同（两者分区都在：P2B:1140 / LOG:712），也不是 GLINK 拓扑配置不同（`kPicassoGlinkAdspTopology`/`kPicassoGlinkMpssTopology` 都已定义且 MPSS 已 adopt）。**直接原因是 MPSS 的 pump 在 §9.103 这次 boot 被自己的 boot-arg 门控关掉了**，且该 pump 还寄生在 ADSP service loop 上、要求 ADSP fresh ready——而本次 ADSP 也 `ready=0`（LOG:1290）。
3. **是 MPSS 固件没跑起来 / 没发布 service 吗？** **未证**。MPSS PAS 认证成功、SMP2P item 435 头由 MPSS 写（`local=1/remote=0`，LOG:1303，`WlanSmem.h:93` 校验），说明固件至少部分执行；但 wlan entry `valid=0`（LOG:1303-1319）说明上层未发布。**在 pump 从未发 VERSION 的前提下，无法区分"MPSS GLINK 协议栈完全没跑"与"MPSS 跑了但 APPS 没驱动握手"**。§9.105 / `GLINK-CTRL-ZERO-ROOTCAUSE.md:14` 也诚实标注这是"最可能假设，非铁证"。

---

## 5. 是否推翻 §9.103？诚实回答

**不推翻 FAIL 结论，但削弱它的因果解释，且不缩短 bring-up 判断。**

- **不推翻的事实层**：LOG:1270/1298 的 `ctrl` 恒全 0 是真实的；`STATE:1205-1207` 的 `judge_geometry.py` FAIL 判据（valid desc `id=478` ctrl 全 0）正确；`STATE:1213-1215`（§9.104）已证几何是在 cmd5→cmd6 满 10s、ready 早已超时后打印，不是"测太早"。这些不受本文影响。
- **被削弱的解释层**：`STATE:1207` 称"首次在 MPSS PIL 全成功 + 设备稳定的最佳硬件状态测到…MPSS GLINK 控通道从未建立"。严格说，这次 boot 的 APPS 侧 pump 被 `=2` 关闭（§3.3），ADSP 自身也没 ready（LOG:1290），因此测到的是"**从未尝试建立**"，不是"尝试后失败"。把它作为"设备侧链路未起"的实证，证据强度弱于 §9.103 的表述。
- **纪律层不变**：本文没有产生任何 PASS 证据，也没有新的真机 discovery node/port；§9.103 的"关闭 WiFi 长线"维持。按 `WIFI-CLOSEOUT-PLAN.md` 的重启 trigger（真机 discovery + live RFSA/PDR 或本质不同新方案），本文**不构成重启 trigger**。
- **对"数周级 bring-up"的影响**：诚实答——**不改变**。本文只定位到一个"从未做过的受控组合"和一处源码门控/注释不一致，属于交接资产；它把"MPSS 栈没起"从"准结论"降回"未验证假设"，但没有提供任何使链路变通的离线动作。

---

## 6. 可证伪的离线下一步（只列只读、可一击判定真伪的）

1. **核对最终镜像 cmdline 实值（首选，能一击证伪本文）**：从 `<WORKSPACE>/backup/versions/pil-geometry-81126648/boot-geometry-final.img` 的 TOM/args 区提取 `sheng-wlan-mpss-online` 的实际数值。本文依据是 `STATE:1199` 记载的 TRIGGER `=2` + 日志零 `mpss-online*` 行；**若实值为 `1`，则"pump 被门控关闭"的推论立即作废**，§9.103 解释恢复原强度。（本次仅扫了 boot.img 前 64KB 未见 `sheng` 字符串——header 后 cmdline 区需按 `STATE:1164-1165` 的 page 0x2000 / args 区口径正确定位，未完成，故标为待验证。）
2. **源码一致性检查（文档/测试级，不改生产代码）**：在 `PicassoWlanStage1Adapter.cpp:445-446` 注释与 `PicassoSmp2pDevice.cpp:645` 门控之间加一条离线断言/检查项，判据 = "注释声称 `=2` 含 pump，则代码门控必须接受 `=2`；否则标注注释陈旧"。此项只固化事实，不改变 FAIL。
3. **明确不可做的**：验证"stage1 + `mpss-online=1` 同 boot"需要真机上机；本任务不 boot，且 §9.103 已关闭长线，故**封存为交接资产**，不派新的离线实现任务。

---

## 7. 证据索引（便于复核）

- 日志：`<WORKSPACE>/backup/versions/pil-geometry-81126648/capture/console-20261201-010509.log` L712-714、853-854、1220、1269-1271、1278-1290、1295-1299、1303-1319、3381。
- 历史成功日志：`<WORKSPACE>/backup/versions/p2b-6772bc31/capture2/console-20261130-073447.log` L1127-1142、1241-1248、1283-1306、1311-1357、1511、1531-1542；同类 30+ 份见 `Grep "qrtr snapshot hello=1"` 结果。
- 源码（pil-geometry-wt，commit 96ec7111，status 干净）：`package/PicassoGlink.cpp:30-31,48,607-641,642-753`；`package/PicassoGlink.h:18-31,131,136-149`；`package/PicassoGlinkProbe.h:1-32,43-63,144-164`；`package/PicassoMpssGlinkDiag.h:6-15,84-171`；`package/PicassoAdspBoot.cpp:115-121,130,142,188-193`；`package/PicassoSmp2pDevice.cpp:457-463,497-527,639-692,694-711`；`package/PicassoWlanStage1Adapter.cpp:424,445-450,636-653`；`package/PicassoWlanModemPil.cpp:21-22,197-216`。
- 文档：`BRINGUP_STATE.md:1034-1037`（ADSP 历史对照）、`:1172`、`:1199`、`:1203-1209`（§9.103）、`:1213-1215`（§9.104）、`:1220`（§9.105）、`GLINK-CTRL-ZERO-ROOTCAUSE.md:12-17,64-68,105-114`。
- git：`git -C <WORKSPACE>/gpu/pil-geometry-wt blame -L 643,646 -- package/PicassoSmp2pDevice.cpp` → `6772bc31`（`==1`）；`git log --oneline -8` → `a86bdcdc`（`=2` 几何，后续未改 pump 门控）。
