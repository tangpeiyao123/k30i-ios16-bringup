# WiFi 线正式关闭收敛交接（FAIL / INVALID 分支预置）

> 状态：**预置交接件**。aop-keepon 第二次（§9.93 有条件 GO）真机结果未入档前先写好，两种结局共用同一收口。
> 只读分析产物：**不改生产代码、不 boot、不联系用户**。
> 依据文件：`<WORKSPACE>/backup/versions/v1-merged/BRINGUP_STATE.md`（下称 `§9.x` 均指此文件行号）、
> `WIFI-EVIDENCE-MATRIX.md`、`HANDOFF.md`。日期：2026-11-30。

---

## 0. 收口语义（先立诚实边界）

**不是"WiFi 永远不可能"，而是"当前条件集下收敛"。**

| 结局 | 含义 | 收口动作 |
|---|---|---|
| **FAIL** | 保电成功（quarantined=0）但 `mpss-glink-check err=-2/-22`，或有效 desc（id=478/valid=1）ctrl 仍全 0 | 拿到 device 一手失败证据 → 按 §9.43 **正式关闭 WiFi 长线** |
| **INVALID** | 观测层再次失败（HOST_OPEN_FAILED / DEVICE_SILENT / 无 PORT OPEN） | 按 §9.93:1139 "再 INVALID 即永久终点" → **观测不可达永久停**，不是设备结论 |

两者都是"停上机"，但证据强度不同：FAIL 是**设备侧链路未起的实证**，INVALID 是**本环境观测通道不可达的实证**。
都**不废弃资产**（§2），trigger 满足按 §9.36 骨架对接重启、不用重写（§9.43:702）。

---

## 1. WiFi 线正式关闭的一手依据清单（逐条带路径/行号）

### 1.1 §9.19 — ID 消歧成功，但 ctrl 全 0 是负面信号（首次定性）

- `BRINGUP_STATE.md:424-427`（一手日志）：
  `mpss-glink-check part=0/1 err=0 ... descCount=2 validDesc=1 ... sendReady=1 kick=unknown`；
  `mpss-glink-desc n=0 id=478 ... ptrValid=1 valid=1 ctrl=00000000/00000000/00000000/00000000`；
  `n=1 id=605 ... ptrValid=0 valid=0 ctrl=00000001/...`（垃圾描述符）。
- `BRINGUP_STATE.md:430`：`ptrValid` 对全 0 也返回 true，`validDesc=1/sendReady=1` **仅证明几何像 desc，不能读成 GLINK transport 活跃**。
- `BRINGUP_STATE.md:432-433`：五要素重评 **2.5/5**（ID ✅ 几何 ✅，mutex/kick 部分、通道名 ❌）；**ctrl 全 0 = 负面信号**，结合 435 valid=0 + WLFW 未 ready，指向 MPSS 侧 GLINK/IPCRTR/WLFW 链路未建立，**不是"底层已就绪只差 AP 发 OPEN"**。
- `BRINGUP_STATE.md:434`：**不能靠第三次只读 boot 解锁**——kick 是写操作，只读 boot 采不到其是否生效，再读 ring 不产生新信息。
- `BRINGUP_STATE.md:440`：到"能扫描 WiFi"仍至少 5 大环节、**数周级**；本次只闭合①的 ID 消歧子步。
- 对收口的意义：**已排除"差一个只读观测就能通"的幻想**，为后续所有关闭裁决定调。

### 1.2 §9.28 — 观测窗口受环境硬约束（镜像已到信息极限）

- `BRINGUP_STATE.md:522-524`：P1d 镜像 sha `9ea9ea43…`，GATE 1/2/3/4 全绿；**唯一改动 = liveness 写块前移到 `mpss-glink-check` 之后**，"写集/门控/实验变量全不变，只为让结果行落在可靠抓取窗口"。
- 对收口的意义：为拿到一条观测已经**反复重排日志位置**（§9.26 结构性截断点），说明串口早期可靠窗口不足以同时容纳等待与结果打印——这是 §9.34 观测封存的前置事实。

### 1.3 §9.40 — 离线协议骨架穷尽（0x45 discovery 只读状态机）

- `BRINGUP_STATE.md:677-683`：新增 0x45 WLFW QRTR discovery **只读 TLV 状态机**，`IDLE→NEW_SERVER_SEEN→QMI_PARSED→RESOLVED`，truncated/len 越界/tlvCount>8 → MALFORMED；**7 个 host case**，fresh-eyes 抓 malformed 身份字段泄漏（worker commit `e94d54a` 修复）；`0x45/instance/node/port 仍是 SECOND-HAND 候选，不写死进 config、不 fabricate`。
- `BRINGUP_STATE.md:682-683`：本地 commits `df7754e`/`e94d54a`，8 case PASS、WLFW checker 25 modes PASS；**待 API push + CI，不上机**。
- 对收口的意义：**离线能做的协议骨架已做到状态机级**，但 0x45 的真实 node/port 只能真机取（§9.43 钥匙②），离线继续写=投机代码。

### 1.4 §9.43 — 正式关闭裁决（FAIL 分支的直接依据）

- `BRINGUP_STATE.md:699`：`picasso_wlan_wlfw_execute`/`snoc_execute`/`qrtr_wlfw_discovery` **唯一调用者全是 host 测试，生产代码零调用 = L1 死代码/只读解析器**，不进内核产物、真机不可兑现。
- `BRINGUP_STATE.md:700`：**"能 host 验证且不依赖未知真机参数"的 WiFi 工作已做完**；再往下要么边际收益近零的重复验证，要么写了无法验证的投机代码，**不为"继续"凑数派活**。
- `BRINGUP_STATE.md:701`：三把重启钥匙——① 真固件 + 合规来源（**已闭环 §9.12**，非瓶颈）② 真机 discovery node/port/service ③ 可靠 GLINK 观测；**一件都不具备且离线均不可取得**。
- `BRINGUP_STATE.md:702-703`：**最终指令：不再派 WiFi 代码活、不再 boot、三把钥匙不齐不激活**；资产（远端 `e6fbf3b`）挂起待命，未来拿到真机 discovery 条件或加载链工程实体按 §9.36 骨架对接；**"不是放弃，是代码层准备已做完、后面需真机条件"**。
- 对收口的意义：**FAIL 分支按本节正式关闭**，措辞照抄"诚实停靠点"。

### 1.5 §9.82 — 2b 观测线放弃（瓶颈定位到上游）

- `BRINGUP_STATE.md:1053`：评审裁决 2b 观测线放弃；把 adopt `-2` 归咎"5s pump 窗口不够"**被证伪（REFUTED）**——`-2` 发生在首 tick 一次性 adopt，与 250 tick pump 预算无关；p1b 一手判据 5/5 PASS：`partsLoaded=30/authenticated=1` 后 desc478 ctrl 全 0、435 valid=0、qrtr service count=0 → **瓶颈在上游 GLINK transport/IPCRTR/WLFW(RFSA/PDR)**。
- `BRINGUP_STATE.md:1056-1060`：FIX-1/2/3 落地（双 arg TRIGGER + GATE4、有界重试、诊断行），本地判据全绿、fresh-eyes 6 项 PASS；**本地 commit `5fb1c2dc` 未 push、不上机、不派 CI**；**工作树 7 项 AOP/Adreno 无关改动全程未混入**。
- `BRINGUP_STATE.md:1062`：**2b 线终点**；真正瓶颈是完整子系统 bring-up（**数周级**），下一钥匙离线不可得；**不等同 WiFi 放弃**。
- 对收口的意义：**观测工具自身的 bug 已修完并留档**，但仍修不了 WiFi；确认瓶颈不在工具层。

### 1.6 §9.86 — 2b 观测线正式关闭 + 根因一手化

- `BRINGUP_STATE.md:1091`：本次 INVALID 根因 device-side = **AOP modem power-off 时 QMP 链路断开（`-57 = QmpDisconnected`）**；这是**第二次**在 MPSS 前置加载链失败（第一次 adopt `-2`、这次 off `-57`），**QRTR dump 两次都不可达 → 坐实"QRTR 不可达"，2b 观测线彻底关闭**，不为 AOP off 修复追加 boot。
- `BRINGUP_STATE.md:1093-1095`：`image=modem on=1 state=3 consumed=1 uncertain=0` 成功（modem on 解决、off 未解决），推翻 §9.19 旧认知"卡 aop-on"；`-57` 源码双点 `PicassoQmp.h:10` / `PicassoQmp.cpp:132`；掉线归因**未定因**（watchdog/PSHOLD 与 AOP off 失败均兼容），不得写成确定因果。
- `BRINGUP_STATE.md:1096`：取证脚本 `verify_2b_aop_off_forensics.py` **17/17 断言 PASS、RC=0**。
- `BRINGUP_STATE.md:1097`：**修 AOP off 上机收益=0**；固件来源已闭环 §9.12；真正离线不可得的是真机 discovery、live RFSA-PDR、加载链工程实体；**在此之前 WiFi 线保持关闭，不做低收益上机；≠ 放弃 WiFi 目标**。
- 对收口的意义：**第二次观测失败被定性为环境/设备侧，不是可修的观测配置**；明确堵住"修 AOP off 再 boot"这条路。

### 1.7 §9.92 / §9.93 — aop-keepon 唯一 boot 与 INVALID 终点线

- `BRINGUP_STATE.md:1130-1133`：`fastboot boot boot-keepon-final.img`（sha `2ce15e8b`，三 arg）RC=0/OKAY/未 flash；recorder **HOST_OPEN_FAILED**（180s 无 COM 口，`total=0 bytes`，日志仅 268B）；<USB_SERIAL_DEV> Status=Unknown/Present=False；`judge_keepon.py` 判 **INVALID RC=2**；**按止损线 INVALID 即停、不追加 boot**。
- `BRINGUP_STATE.md:1134`：**本次未拿到任何 device 证据**（不同于双 arg boot 拿到 AOP -57）。
- `BRINGUP_STATE.md:1137-1139`（§9.93 评审）：根因 = **观测层时序/USB 枚举错位，非设备崩溃**（零 PORT FAILED、fastboot 态本无 <USB_SERIAL_DEV>、boot RC=0 证明 boot 瞬间通信正常）；SOP 纠错"看到 PORT OPEN 才 boot"物理不可实现；**有条件 GO 再试唯一一次**，硬约束"**再 INVALID 即永久终点**"（HOST_OPEN_FAILED→设备/USB 枚举层永久停；DEVICE_SILENT→设备 kernel 未起同样停）。
- 对收口的意义：**INVALID 分支的直接依据**。第二次若仍 INVALID，按 1139 永久停，无需再评审。

### 1.8 WIFI-EVIDENCE-MATRIX.md — 证据矩阵（判据假阳性的来源）

文件：`<WORKSPACE>/backup/versions/v1-merged/WIFI-EVIDENCE-MATRIX.md`

- `:26-30`（矩阵）：有效 `n=0 id=478` 在所有 boot 中 `ctrl=00000000/...`；`n=1 id=605`（`ptrValid=0 valid=0`）反复出现 `ctrl=00000001/...`；**"所有历史 boot 中 desc478 ctrl 四元组恒为全 0"**。
- `:31-32`：`servreg` 唯一命中是 `PICASSO_ADSP servloc ... name=tms/servreg`，**非 WLAN PD**；**全批日志无 `wlan_pd` / `error=41`**；**QMI WLFW discovery / PICASSO_WLAN qrtr 全批 0 命中**。
- `:87-92`（结论 1）：历史 ctrl 非零**不在有效描述符上**，"从未非零"假设不成立；实验若用"任意 ctrl 非零"判据会**假阳性**；PASS 判据必须绑定 `id=478 / valid=1` 并排除 id=605。
- `:94-97`（结论 2）：P1b 已满足 MPSS 真正加载（`partsLoaded=30 authenticated=1`，:1256）与 SMEM 布局可见（:1257），但 `item435 valid=0`（:1263）+ desc478 ctrl 全 0（:1258）+ `kick=unknown` → **PIL 加载 ≠ GLINK 控通道就绪**。
- `:99-103`（结论 3）：B1/B2 p2b capture **不打印** `mpss-glink-desc`/`diag-survey`/`partsLoaded`；沿用 p2b variant 将拿不到 id=478 ctrl，**不能据此判 PASS/FAIL**。
- `:105-108`（结论 4）：已知失败态基线 `wlan_pd error=41`（team-lead 提供、日志无字面命中）、`adopt error=-2 fail-stop`、`diag-survey result=-60`、`rc=-60 quarantined=1`；aop-keepon 后这些值不变则说明保电未改变 modem handshake。
- `:110-114`（结论 5）：**有效描述符 ctrl 非零在全部历史 boot 中从未出现**；item435 valid=0、WLFW service 从未上线；aop-keepon 若仅保持 AOP 开启而不改变 GLINK 控通道写入，**PASS 概率低**；仍全 0 则回到 item435/servreg/wlan_pd 一侧。

### 1.9 辅助依据（资产/固件已闭环，反证"不是缺固件"）

- `BRINGUP_STATE.md:361-363`（§9.12）：`wlanmdsp.mbn` 早已在本机 `<WORKSPACE>/firmware/modem-image/wlanmdsp.mbn`（3,871,128B，sha `ec5c687c…c1e0`），真 ELF32/ARM，来源"用户本人设备 TWRP 3.5.2 只读 dump"；配套 38 个 `bdwlan.*` BDF + `bdf_g7a/g7ac/j9/j9a.bin` + `WCNSS_qcom_cfg.ini` 齐全 → **"真固件+合规来源"两条件早已满足**。
- `BRINGUP_STATE.md:1098`（§9.87 订正）：旧文档"固件合规来源离线不可得/需新授权"属陈旧快照错贴；sha256 复核一致；**用户无需再提供/下载/授权固件**。
- `BRINGUP_STATE.md:634`（§9.36）：WLFW 11 步骨架判据与"execute() 仍不被内核调用（L1 死代码，不包装成'离可用更近'）"红线。
- `BRINGUP_STATE.md:713-719`（§9.45）：授权障碍解除但**技术结论不变**；翻盘唯一合法依据是"存在本质不同的新方案"，不是"用户想试"；pstore/ramoops、持久化写结果、stage1 更早触发、pre-timeout liveness **逐条不成立**；**没有本质不同、有真实成功概率的新 boot 方案，不为照顾情绪设计大概率失败的 boot**。

---

## 2. 已落地资产清单（不废弃，留档待未来重启）

### 2.1 远端分支

| 分支 | tip | 内容 | 依据 |
|---|---|---|---|
| `wlan/rail-name-fix` | `e6fbf3b` | WLFW canonical 11 步协议骨架 + 0x45 discovery 只读 TLV 状态机；CI 全绿（host-checks `46160141280`、boot.img `46160154983`）；纯 header/只读解析器、无内核调用链改动 | `BRINGUP_STATE.md:686,689,692-695`（§9.41/§9.42） |
| `wlan/aop-keepon` | `f680c7b6` | keepAopOn 实验线：`sheng-wlan-aop-keepon=1` 跳过 aop(false)、modem 保电 + 只读 diagSurveyPeer；三 arg 镜像；本地等价 commit `048e01a0` worktree `/d/k30i-gpu/aop-keepon-wt` | `BRINGUP_STATE.md:1103-1107,1113`（§9.88/§9.89）；`HANDOFF.md:5-9` |
| `q2/app-prototype` | `17f152d` | Q2 V1 出包（与 WiFi 完全隔离） | `BRINGUP_STATE.md:771-773`（§9.52） |

### 2.2 本地未推的 7 项 AOP/Adreno 改动（**保留、不混入任何新提交**）

worktree `/d/k30i-gpu/wlan-buildchain-wt`，分支 `wlan/rail-name-fix`，本地 HEAD `5fb1c2dc`（未 push，§9.82:1060）：

```
 M drivers/NativeAdrenoPicasso/Adreno620Cp.cpp
 M package/PicassoAdspBoot.h
 M package/PicassoAop.cpp
 M scripts/check-picasso-smp2p.py
 M scripts/tests/picasso-aop-host.cpp
?? package/PicassoGlinkProbe.h
?? scripts/tests/picasso-mpss-qrtr-host.cpp
```

另有本地 commit `5fb1c2dc`（FIX-1/2/3，2 文件 +101/-25，未 push、不上机、不派 CI，§9.82:1060）。
**规则**：重启 WiFi 时先确认这 7 项与 5fb1c2dc 的归属，禁止用 API push 的 `base_tree` 增量把它们误带进远端（§9.89:1112-1114 的树重建教训）。

### 2.3 固件资产（合规来源已闭环）

- `<WORKSPACE>/firmware/modem-image/wlanmdsp.mbn`：3,871,128 B，sha256 `ec5c687c3e58dd5c06804a828abccc2c103fcb72112498876a2075ce30c5c1e0`（`firmware-manifest.json:1661-1664` 逐字一致，§9.12:361 / §9.87:1098）。
- BDF：本机 42 个 `bdwlan.*` / `bdf_*`（§9.12:361 记 38 个 bdwlan + `bdf_g7a/g7ac/j9/j9a.bin` + `WCNSS_qcom_cfg.ini`）；逐条 sha256 校验 0 不符（§9.91:1126）；**id 只能从真机 WLFW CAP_RESP 取，不可按 DTB board-id 猜**（`WLAN-BDF-SELECTION.md`，§9.91:1126）。

### 2.4 判据 / 取证脚本（全部离线可复跑）

| 脚本 | 路径 | 依据 |
|---|---|---|
| `judge_keepon.py`（三态 PASS=0/FAIL=1/INVALID=2，只认 id=478 valid=1 ptrValid=1 的 ctrl 非零） | `/d/k30i-gpu/aop-keepon-wt/out/judge_keepon.py` | `BRINGUP_STATE.md:1117-1118,1133`；`HANDOFF.md:9` |
| `judge_2b_boot.py`（三态，PASS=qrtr-online adopted=1 且 services>0） | `/d/k30i-gpu/wlan-buildchain-wt/out/apipush/judge_2b_boot.py` | `BRINGUP_STATE.md:1068` |
| `verify_2b_forensics.py`（17 断言 PASS） | `/d/k30i-gpu/wlan-buildchain-wt/out/apipush/verify_2b_forensics.py` | `BRINGUP_STATE.md:1047` |
| `verify_2b_aop_off_forensics.py`（17/17 PASS） | `/d/k30i-gpu/wlan-buildchain-wt/out/apipush/verify_2b_aop_off_forensics.py` | `BRINGUP_STATE.md:1096` |
| `postprocess_keepon.py`（三 arg 注入，GATE1-4 + 篡改 fail-closed） | `/d/k30i-gpu/proto-user-app/postprocess_keepon.py` | `BRINGUP_STATE.md:1106` |

### 2.5 交接 / 研究文档（均留在 `<WORKSPACE>/backup/versions/v1-merged/`）

`BRINGUP_STATE.md`（§9 全史）、`HANDOFF.md`、`WIFI-EVIDENCE-MATRIX.md`、`WLAN-BDF-SELECTION.md`、
`AOP-KEEPON-EXECUTION-SOP.md`、`PHASE2B-FIX-SPEC.md`、`ONLINE-CHECK-criteria.md`、`RECOVERY-pathB-plan.md`、
`q2-app-prototype-research.md`、`wifi-428-wire-research.md`、`wifi-mpss-glink-wire-research.md`、`wifi-qmi-wlfw-research.md`。
上机镜像留档：`<WORKSPACE>/backup/versions/aop-keepon-f680c7b6/boot-keepon-final.img`（sha `2ce15e8b…624f`，102,854,656 B，三 arg，GATE1-4 全绿，`HANDOFF.md:7`）。

---

## 3. 重启 WiFi 的明确 trigger 条件（避免无意义反复 boot）

**总原则（§9.45:713-719）**：只有"**本质不同的新方案 + 真实成功概率 + 写死判据**"才允许重启；
"用户想试"、盲目重放、情绪驱动、为凑数派活**都不是 trigger**。

### 3.1 三把钥匙（§9.43:701；§9.86:1097）—— 缺一不可

| 钥匙 | 现状 | 满足时的具体形态 |
|---|---|---|
| ① 真固件 + 合规来源 | **已闭环**（§9.12:361 / §9.87:1098） | 不再是 trigger；资产在 §2.3 留档 |
| ② 真机 discovery node/port/service | **未取得**（`WIFI-EVIDENCE-MATRIX.md:32` 全批 0 命中；§9.91:1126 id 只能 CAP_RESP 取） | 真机 QRTR 抓包拿到真实 node/port/service，**且不写死 QMI 标识**（§9.43:701） |
| ③ 可靠 GLINK 观测 | **本环境已证伪**（§9.34:582-591 四次 boot 全毁在观测；§9.86 两次 QRTR 不可达） | 出现**本质不同**的观测通道，能同时容纳"足够等待"+"结果打印"；仅"修 COM 口重试"不算（§9.93 已给一次，再 INVALID 永久停） |

### 3.2 加载链工程实体（第四类 trigger，§9.86:1097）

SCM/TZ wlan PIL、TQFTP、RFSA/RMTFS/PDR、QMI WLFW、ath10k SNOC/DMA、Apple80211 ABI ——
需**外部工程实体或上游移植落地**（作者已明言 WLAN 是 separate bring-up，§9.83:1065 DEAD_WAIT）。
拿到实体后按 §9.36 已验证骨架对接，**不用重写**（§9.43:702）。

### 3.3 PASS 分支的特殊 trigger（不在本次 closeout 结局内，但留档）

若 aop-keepon 判 **PASS**（有效 id=478 ctrl 由 0 变非零）：按 §9.88:1102 **另评审**做受控写 IPCRTR OPEN，
并回到 §9.21-9.22 的严格边界（只发 VERSION、写前全 0 断言、`(0,2)` 零改动、不 flash、rollback 在手）。
这是"链路活→上层"的新实验，**不属于现有资产的重启**，需独立评审授权。

### 3.4 明确不触发（写死）

- 修 AOP off 再上机：§9.86:1097 收益=0。
- 等上游作者更新：§9.83:1066 DEAD_WAIT，且承诺粒度只到 WLAN/MSA 常量，不匹配 bring-up。
- 再次"观测失败→修通道→重 boot"：§9.93:1139 第二次 INVALID 即**永久终点**。
-  resurrect pstore/ramoops、持久化写结果、stage1 更早触发、pre-timeout liveness：§9.45:714-718 逐条 NO-GO。
- 为"照顾情绪"设计大概率失败 boot：§9.45:718 明令禁止。

---

## 4. Q2 装 App 线接管（WiFi 关闭后的唯一推进重点）

### 4.1 Q2 现状（一手，来自 §8 调研 + §9.45-9.53）

| 维度 | 现状 | 路径/行号 |
|---|---|---|
| **trust 非瓶颈** | `media-trust.bundle` 已是 6 模块多条目，`bluetoothd`/`BlueTool`（MH_EXECUTE kind=2）cdhash 就在其中，且 BlueTool 已在真机执行 | `BRINGUP_STATE.md:231`（§8.5）、`console-20261122-093517.log:2941` pid 132 |
| **identity kind6/8 → 需扩 kind=2** | `identity()` 只放行 GPU 的 kind 6/8，自建 App 是 thin arm64 MH_EXECUTE(kind=2) 必须放行 | `BRINGUP_STATE.md:216-219`（§8.4）、`:719`（§9.45）、`:724`（§9.46） |
| **ls-rebuild 12 app 固定** | 探针硬编码 `found==0xfff` 只认 12 个系统 app；q2hello 是裸二进制不在这集合，计数需 12→13 同步；**改 0x1fff 会置 bit12 永不满足→LS rebuild 永不触发** | `BRINGUP_STATE.md:725-726`（§9.46）、`:322` |
| **真正工作量在 addon 白名单** | `picasso_media_addon_entry` 按 count/index/name/mode 四重硬校验，`check-picasso-input-cache.py:38-47`、`check-picasso-bluetooth-identity.py` 把 12/13/22 写死；加一个 App = 改内核 + 改 3 个 checker | `BRINGUP_STATE.md:235`（§8.5） |
| **装自建图标可行** | V1 已 CI 出包：thin arm64 kind=2 App 262,740 B / cdhash `48e1a3bb` / ad-hoc SHA256，trust module 6→7，计数 22→23 自洽 | `BRINGUP_STATE.md:771-773`（§9.52）、`:728`（§9.46） |
| **微信登录不可行** | FairPlay（App Store 版加密需脱壳）+ Secure Enclave 硬件缺失 + 无网络三堵硬墙；即便成功上限只是桌面出现一个自建图标 | `BRINGUP_STATE.md:220,227`（§8.4）、`:779-780`（§9.53） |
| **V2 真机 boot NO-GO** | 首启删 LS csstore + 写 Data **不可逆**；设备是当前唯一跑通可用的桌面；Q2 无 fetch/finalize/GATE 脚本；收益有限 | `BRINGUP_STATE.md:775-784`（§9.53） |
| **隔离约束** | Q2 从 known-good `054f0d8` 独立分支，**绝不与 WiFi 混、不同一次 boot**（Q2 首启会污染 WiFi 诊断已知状态） | `BRINGUP_STATE.md:238,719,784` |

### 4.2 Q2 重启的第一个离线动作（有判据、有交付物）

**动作名：Q2 V2 "零不可逆"就绪预检（readiness gate）。**
理由：V2 NO-GO 的唯一硬理由不是技术不可能，而是**"写 Data 不可逆 + 工具链缺口 + 收益有限"**（§9.53:780-781）。
在申请任何真机窗口之前，先用离线动作把这两项收成"可验证清单"——符合 §8.5:239
"离线可验在 Windows 完成、只有编译签名必须 macOS"的分层原则，且**不写 Data、不 boot、不碰设备**。

**交付物（全部离线、可复核）**：

1. `<WORKSPACE>/backup/versions/v1-merged/Q2-V2-READINESS.md` —— 锁定 V2 准入判据与回滚契约：
   - V1 三产物（boot.img / data-seed / signed-media）sha256 与 §9.52 留档一致；
   - q2hello Mach-O kind=2 / cdhash `48e1a3bb` / 262,740 B 与 trust module 条目一致；
   - 计数 22→23 与 ls-rebuild 12→13 自洽（bt / input-cache / addon_entry / ls-rebuild 四处，§9.46:724-725）；
   - 回滚清单：known-good `054f0d8` seed sha、Data UUID `<DEVICE_UUID>`（§9.13:370）、rollback-manifest **只读校验**。

2. `<WORKSPACE>/gpu/q2-wt/scripts/verify_q2_v2_readiness.py` —— fail-closed 判据脚本（仿 `check-q2-app.py` 的零改基线风格，§9.9:326）：
   - **PASS(rc=0)**：所有 sha / kind / cdhash / 计数 / UUID 断言通过 **且全程零写 Data** → 才允许进入 V2 真机窗口申请；
   - **FAIL(rc=1)**：任一断言不符 → STOP，先修产物一致性；
   - **INVALID(rc=2)**：产物缺失或无法只读读取 → STOP，不猜值。

3. 判据输出留档：逐项断言日志 + rc，写入 `WIFI-CLOSEOUT-PLAN` 的后续状态行或新交接件。

**诚实上限**：即便 readiness 全绿、后续 V2 获批，成功也**只是桌面出现自建图标**，装不出能登录的微信（§9.53:779，§8.4:220）。
Q2 的价值是"技术上证明能装出自建 App"闭环，不是恢复日用能力。

---

## 5. 收口声明

- **当前条件集下收敛**：三把钥匙缺（固件那把已闭环、其余两把离线不可得）、观测层连续失败（2b 两次 + aop-keepon HOST_OPEN_FAILED）、WiFi 生产代码零调用（L1 死代码）、离线协议骨架已穷尽（§9.43:699-703、§9.86:1097、§9.92:1133-1134、§9.93:1139）。
- **不废弃资产**：远端 `e6fbf3b` / `f680c7b6`、本地 7 项改动 + `5fb1c2dc`、固件与 BDF、判据脚本、交接文档**全部留档**；trigger 满足按 §9.36 骨架对接重启，不用重写（§9.43:702）。
- **重启的唯一合法依据**：§3 的 trigger（本质不同的新方案 + 真实成功概率 + 写死判据）。未满足前不再 boot、不再派 WiFi 代码活；精力转 §4 的 Q2 线。
- **不是"WiFi 永远不可能"**：是"代码层准备已做完，后面需真机条件"（§9.43:703）。条件到位，随时重启。
