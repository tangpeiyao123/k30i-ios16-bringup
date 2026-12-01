# MPSS GLINK 描述符 ctrl 四元组恒 0 —— 一手根因分析

任务来源：team-lead 并行研究派单（general-purpose-6），2026-12-01。
性质：**只读分析 + 交接件**。不改生产代码、不 boot、不联系用户。**不改变 §9.103 的 FAIL 关闭结论**。
一手日志：`<WORKSPACE>/backup/versions/pil-geometry-81126648/capture/console-20261201-010509.log`（13193 行，下称 LOG:行号）。
代码：`<WORKSPACE>/gpu/pil-geometry-wt/`（pil-geometry 镜像对应工作树，下称 WT）。

---

## 0. 结论摘要（先给判断）

1. **ctrl 四元组 = 32B 描述符的前 16 字节，按小端 4×u32 解释为 `[TX tail, TX head, RX tail, RX head]`，字节偏移 0/4/8/12。** 这是**仓库内一手**（`PicassoGlinkProbe.h:25,121-124,142-143`；`PASS-BRANCH-IPCRTR-PLAN.md:115`），并由 `PicassoGlink.cpp` 的真实读写方向交叉验证。**本地 pin 的上游源码里没有 GLINK ring 头文件**（见 §1.3），所以"上游 struct 名"不可考，不能冒充一手。
2. **四个字段不是同一方写**：`+0 TX tail` 与 `+12 RX head` 由**对端 MPSS** 写；`+4 TX head` 与 `+8 RX tail` 由**本端 APPS** 写（WT `PicassoGlink.cpp:30,31,48` 与 `:664,665,702`；`BRINGUP_STATE.md:465`）。注意 `PicassoGlinkProbe.h:136-141` 的注释把"TX 两字段=APPS、RX 两字段=peer"写反了一半，**该注释不可作为所有权判据**。
3. **全 0 的准确含义 = ring 处于"双方都没有任何数据在途"的原初/空闲态**，不是一个能单独判定"未初始化"的证据：`+0=0` MPSS 没消费过 TX、`+12=0` MPSS 没产出过 RX、`+4=0` APPS 没发过帧、`+8=0` APPS 没消费过 RX。它**同时也是 `prepare_glink` 创建时的合法初态**（`PicassoGlink.cpp:162-166`；`BRINGUP_STATE.md:466`）。**要把"空闲"和"栈没起"分开，唯一判据是写+kick 后看 `desc+12` 是否变化**——该实验 5 次全毁在观测环节（§9.29/9.34/9.39），永久封存。所以"MPSS 侧 GLINK/IPCRTR/WLFW 栈未运行"是**最可能假设（推断），非铁证**。
4. **sendReady=1 与 ctrl 全 0 不矛盾**：`sendReady` 是 `validDesc>0` 的直接映射（`PicassoGlinkProbe.h:152`），而 `ptrValid` 的判据是"8 对齐 + `< size`"，**0 天然满足两条**（`PicassoGlinkProbe.h:144-147`）。`sendReady` 在代码里被明确标成 `GEOMETRY-ONLY`（`:31-32,62`）。把它读成"链路已活"是误读，`BRINGUP_STATE.md:430` 已强制 caveat。
5. **peerPolls=933 是"真的没起"，不是"读错 bit"**：L1303 显示 item 435 `valid=0`，L1304-1319 显示 16 个 entry 全部无 `wlan` 名字、value=0；`WlanSmem.h:95` 按 `valid` 循环 → `found=0` → `:108` 返回 -2 → `cbPollPeer` 走 `Stage1Adapter.cpp:502` continue / `:509` return -2 → ready 循环 `error==0` 永不成立 → `PicassoWlanModemPil.cpp:216` 置 -60。**bit 语义之争在这里是 moot 的：根本没有 wlan value 送到 bit 判断那一步。**
6. **让 ctrl 非零的上游缺口是完整子系统 bring-up，离线没有可使其翻转的动作**。最小可离线交付物是"判据/语义固化 + 交接"（本文 + 已有 checker），不是新协议代码；真要推进必须真机 discovery 或本质不同的新观测方案（§4.3）。

---

## 1. ctrl 字段语义（偏移 / 字段 / 谁写）

### 1.1 布局与结构名

| 项 | 结论 | 证据 |
|---|---|---|
| 承载实体 | SMEM (0,1) 私有分区的 32B item `id=478`, `off=fb030`, `size=32` | LOG:1270；`wifi-mpss-glink-wire-research.md:28-31` |
| 快照结构 | `struct picasso_glink_probe_desc { uint16_t id; uint32_t off,size; bool stable,ptrValid,valid; uint8_t ctrl[16]; }` | WT `package/PicassoGlinkProbe.h:43-50` |
| 快照范围 | **只读前 16B**（`first[16]/after[16]` 双读），后 16B **从未被解析** | `PicassoGlinkProbe.h:128-134`；"打完整 ring 快照"仍是未执行建议 `PASS-BRANCH-IPCRTR-PLAN.md:112-118`；"核 +16..+28 是否指向 tx480/rx611 基址"仍是开放项 `BRINGUP_STATE.md:545` |
| 四元组字节布局 | 小端 4×u32：`ctrl[0..3]=@+0`, `[4..7]=@+4`, `[8..11]=@+8`, `[12..15]=@+12` | 打印端 `Stage1Adapter.cpp:658-661`；读数端 `PicassoGlinkProbe.h:142-143` |
| 字段命名 | `@+0 TX tail` / `@+4 TX head` / `@+8 RX tail` / `@+12 RX head` | `PicassoGlinkProbe.h:25,121-124`；`PASS-BRANCH-IPCRTR-PLAN.md:115` |

### 1.2 谁写（交替所有，不是"TX 全 APPS / RX 全 peer"）

| 偏移 | 字段 | 写方 | 一手证据（代码行为） |
|---|---|---|---|
| `+0` | TX tail | **peer (MPSS)** | `PicassoGlink.cpp:30` 读 `desc.offset` 作 tail；`:31` 校验 `tail < tx.size`；APPS 侧**无**对该偏移的 `wr()` |
| `+4` | TX head | **APPS** | `PicassoGlink.cpp:48` `wr(io, s, s->desc.offset + 4, next)`；`:46` 注释 "publish payload before APPS TX head" |
| `+8` | RX tail | **APPS** | `PicassoGlink.cpp:702` `wr(io, s, s->desc.offset + 8, next)`；`:665` 校验 `tail == s->rxTail`（本地维护） |
| `+12` | RX head | **peer (MPSS)** | `PicassoGlink.cpp:664` 读 `desc.offset + 12` 作 head；`:667` 注释 "acquire peer's payload after its atomic RX head"；APPS 侧**无**对该偏移的 `wr()` |

评审独立代码级复核给出同一结论：`BRINGUP_STATE.md:465` —— "desc+0 TX tail(peer写)、desc+4 TX head(APPS写)、desc+8 RX tail(APPS写)、desc+12 RX head(peer写)"。

**冲突标注（诚实）**：`PicassoGlinkProbe.h:136-141` 注释称 `[TX tail, TX head] are APPS-owned`、`[RX tail, RX head] are peer-owned`，与上表在 `+0`、`+8` 两处矛盾。该注释的作用是**解释为什么 probe 对 TX 做越界校验、对 RX 只做对齐校验**（`:144-147`），不是所有权证明。判据请以上表和 §9.22 为准。这是 probe 文档的一处**描述性缺陷**（不影响其读数逻辑），可作为交接件里的最小文档修复项。

### 1.3 上游源码核查结果：**没有 pin 到 GLINK ring 头**

- `SOURCE-PIN.md:8-14` 只 pin 了 `greearb/ath10k-ct@fcbdb70d` 的 `qmi_wlfw_v01.h/.c`、`qmi.c`、`qmi.h`（`qmi.h` 还缺失），**没有任何 GLINK/SMEM ring 文件**。
- `<WORKSPACE>/backup/bluesprint/ath10k-ct/` 是 QMI 蓝本，不含 GLINK 结构。
- `hakios-ref/` 实际只有 12 个文件：`hakios.{apple80211,lx,net,sta,wifi,wlan,wlfw}*`、`lx_80211.c`；`hakios.wlfw.c:101-104` 只有 QMI `node/port` 连接逻辑，**无 GLINK/RFSA/RMTFS/PDR 源码**（§9.10 提到的 "hakios-thyme cellular.md 已实现 RMTFS/TFTP/servreg 可抄" 在本机**没有一手副本**）。
- 全盘搜索 `*glink*` 源文件只命中本仓库 `PicassoGlink*` / `PicassoMpssGlinkDiag.h` 和测试脚本，无 Linux `qcom_glink_smem.c` 类上游文件。

**结论**：四元组字段名是**仓库内一手 + 代码读写方向交叉印证**，不是上游 GLINK 头文件逐字抄录；上游 struct 名**未知，标注为未 pin**。不要把它写成"上游定义"。

### 1.4 非零意味着什么 / 全 0 意味着什么

- 非零（**且必须落在 id=478/valid=1 的有效描述符上**）：对端在本 edge 有在途数据（TX tail/RX head 由 MPSS 推进），或本端已发过帧（TX head/RX tail 由 APPS 推进）。`PASS-BRANCH-IPCRTR-PLAN.md:109,129` 把"PASS 态 ring 非零"定义为有对端在途数据。
- 全 0：双方都没推进过游标。注意 **`id=605` 的 `ctrl=00000001/...` 是无效残留**（LOG:1271，`ptrValid=0 valid=0`），历史上反复出现，用"任意 ctrl 非零"判据会假阳性——`WIFI-EVIDENCE-MATRIX.md:87-92`、`BRINGUP_STATE.md:1117-1118` 已固化此陷阱；本次 judge_geometry.py 已正确排除（§9.103:1205）。

---

## 2. 全 0 的准确含义 + 与 sendReady 的矛盾解释

### 2.1 全 0 不是"未初始化"的充分证据

- `prepare_glink` 创建时把 desc/tx 的整段 payload 写 0（循环 `offset=0..total`，只有 header 位置写非零），WT `PicassoSmp2p.cpp:162-166`；评审据此明确 "全 0 ctrl = 合法空 ring 初始态，**不是未初始化**"，`BRINGUP_STATE.md:466`。
- MPSS edge 的 478/480/611 是**对端已发布、APPS adopt** 的（`PicassoSmp2p.cpp:180-208`；`BRINGUP_STATE.md:437` 证伪 `478+i` 跨 edge 抄写），所以全 0 也可能是"对端建好 ring 但双方都还没跑 transport"。
- **判别器只有一个**：受控写 APPS-owned 的 `desc+4` + IPCC kick，然后在**足够窗口**内看 peer-owned 的 `desc+12` 是否变化（`BRINGUP_STATE.md:457-470`）。该实验 5 次全部毁在观测：P1d 0ms 假阴性（§9.29:534-541）、P1e 结果被 reboot 吞（§9.34:584-590）、P2-shard INVALID+PANIC（§9.39:665-673）。**因此 a/b 分支从未被 decisive 判定。**

### 2.2 本次日志的时序：全 0 是"等满 10 秒后的结果"，不是"测太早"

- `PicassoWlanModemPil.cpp:21` `timeoutMs=10000`；`:202` deadline=now+10000；`:214` 每轮 `IOSleep(10)`；`:216` 超时置 -60。
- `cmd6` 是 `stop()` 内部的 PAS RESET（`PicassoWlanModemPil.cpp:109`），在 `error=-60 goto out` **之后**才执行；几何在 cmd6 打印时 ready 早已超时。LOG:1220 `pas cmd=5 t=138936` → LOG:1265 `rpmh rail off t=148967` = 10031ms，独立复跑确认（§9.104:1213-1215）。
- 933 × 10ms ≈ 9.33s，加上每轮 SMEM 枚举/wlan entry 双读开销凑满 10s，与 `peerPolls=933`（LOG:1296）自洽。

### 2.3 sendReady=1 的机械推导（无矛盾）

`PicassoGlinkProbe.h` 的判定链：

1. `:148` `d.valid = d.stable && d.ptrValid`
2. `:147` `d.ptrValid = txOk && rxOk`
3. `:144-145` `txOk = txPresent && !(txTail&7) && !(txHead&7) && txTail<txSize && txHead<txSize`
4. `:146` `rxOk = !(rxTail&7) && !(rxHead&7)`
5. `:149` `if (d.valid) ++out->validDesc`
6. `:152` `if (out->validDesc) { out->sendReady = true; return 0; }`

把 `ctrl=0/0/0/0` 代入：`0&7==0` 成立、`0 < 16384` 成立、`0 < 4096` 成立 → `txOk=rxOk=ptrValid=valid=true` → `validDesc=1` → `sendReady=1`。

**所以 sendReady=1 是零值通过几何校验的必然结果，不是链路活性证明。** 代码自己写明 `sendReady` 是 "one valid desc + tx FIFO (**geometry only**)"（`:62`）和 "GEOMETRY-ONLY indication ... ownership, channel intent and kick remain unknowns"（`:31-32`）；§9.19:430 同样强制 caveat。LOG:1269 的 `sendReady=1 kick=unknown` 本身就是 probe 的自述边界。

---

## 3. peerPolls=933 是"真的没起"还是"读错 bit"

### 3.1 933 的计数来源（是超时计数，不是 933 次 bit 判读）

- 计数点只有两处：`peerAbsent()` 的 `++r->st->peerPolls`（`PicassoWlanModemPil.cpp:51`），被 `:156`（peer-preflight）和 `:188`（peer-before-auth）调用 = 2 次；ready 循环 `++state->peerPolls`（`:206`）= 约 931 次。
- ready 循环**没有**按任何"ready bit"轮询成功条件，只有 `error == 0 && !e.restart && !(e.hasValue && (e.value & 1))`（`:207`）：bit0=1 被当作 stale/reset 拒绝（注释 `:195-200,208-209`）。
- `cfg->readyBit = 2` 只定义于 `PicassoWlanModemPil.cpp:22` 和头文件 `:65`（"bit semantics unresolved"），**全代码零使用**；`handoverBit=4` 只用于 `state->handed`（`:211`）。所以 §9.x "wlan bit unresolved" 属实，代码刻意不 gate。

### 3.2 cbPollPeer 读的是什么

`Stage1Adapter.cpp:471` 固定读 item 435/428；`:496` 调 `wlan_smp2p_wlan(&io, &item, ...)`；`WlanSmem.h:111-112` 转 `wlan_smp2p_entry(...,"wlan",value)`；`:103` `candidate = wlan_sm32(e+16)` —— **读的是整个 32-bit value，不是某个 bit**；bit 判断只在 ready 循环里做（上一节）。

### 3.3 一手判据：item 435 存在但没有 wlan entry

- LOG:1302：item 435 `find=0`，`item-size=154` —— 不是"item 不存在"。
- LOG:1303：`magic=504d5324 ver=1 local=1 remote=0 total=16 **valid=0**`。`local=1/remote=0` 说明**头部是 MPSS(1) 写的**（`WlanSmem.h:93` 校验 `h+8==local, h+10==remote`），即 MPSS 确实初始化了 item 骨架。
- LOG:1304-1319：16 个 entry 名字全是 `................`（非 `wlan`），`value=00000000`。
- 推导：`WlanSmem.h:95` `for (i=0; i<valid; ++i)` 在 `valid=0` 时**一次都不执行** → `:108` `if (!found) return -2` → `Stage1Adapter.cpp:502` `if (parsed == -2) continue` → `:509` `return -2` → `PicassoWlanModemPil.cpp:207` 的 `error==0` 永假 → `:216` `-60`。
- 旁证：LOG:1320 item 428 `find=-2`；LOG:1321-1323 全局分区 435/428 均 `find=-2`；LOG:714 早段 `item=428 found=-2 parsed=-2 wlan=0`。
- 全日志 `PICASSO_MPSS` 自报行 **0 条**（观测盲区，§9.35:609），全日志 `QMI WLFW discovery / PICASSO_WLAN qrtr` 零命中（`WIFI-EVIDENCE-MATRIX.md:84`）。

**判定**：933 = **真的没起**（在 SMP2P wlan 发布层面：MPSS 写了 item 头但没发布任何 entry）。不是读错 bit——根本没有任何 wlan value 送到位判断。**边界（诚实）**：这不能区分"MPSS GLINK 协议栈完全没跑"与"MPSS 跑了但 wlan entry 由更高层发布、更高层没到"，两者在本观测下同形；ADSP 边同硬件 QRTR 是活的（`BRINGUP_STATE.md:1037`），问题特指 MPSS (0,1) edge。

---

## 4. 上游缺什么 / 最小可离线推进项

### 4.1 缺口清单（按链序）

| 环节 | 状态 | 证据 |
|---|---|---|
| PAS 认证 / 固件加载 | ✅ 本轮已闭环：`partsLoaded=30 authenticated=1`（LOG:1296），cmd5 error=0（LOG:1220） | LOG:1220,1296 |
| MPSS GLINK transport | ❌ 控通道从未建立（最佳硬件态下有效 desc ctrl 仍全 0） | LOG:1270,1298；§9.103:1206-1207 |
| SMP2P wlan 发布 | ❌ item 435 `valid=0`、16 entry 全空 | LOG:1303-1319 |
| IPCRTR / QRTR discovery | ❌ XNU 侧无真 AF_QIPCRTR；本地解析器只认 ADSP servreg 0x42/0x4a01 | §9.10:335；`PASS-BRANCH-IPCRTR-PLAN.md:98` |
| RFSA(0x1c/1/1)、RMTFS(0x0e) | ❌ "缺 RFSA 是 WLFW 不发布的真因"；本库无 RMTFS 实体 | §9.10:338-339；`wifi-mpss-glink-wire-research.md:125` |
| servreg / PDR / wlan_pd | ❌ 只有静态 jsn DB（`modemuw.jsn`: wlan_pd/inst180/provider=wlan/service=fw）；servreg 唯一命中是 ADSP `tms/servreg`，无 wlan_pd/error=41 | §9.10:338；`SOURCE-PIN.md:40-43`；`WIFI-EVIDENCE-MATRIX.md:84` |
| QMI WLFW 11 步 + 0x45 | ⚠️ 离线骨架已落地（host-only，生产零调用 = L1 死代码） | §9.41/§9.42，`WIFI-CLOSEOUT-PLAN.md:51`；`SOURCE-PIN.md:22-36` |
| ath10k SNOC / Apple80211 ABI | ❌ 未起 | §9.19:440；`WIFI-CLOSEOUT-PLAN.md:226` |

### 4.2 为什么"让 ctrl 非零"没有离线动作

- ctrl 的 peer-owned 两字段（`+0`/`+12`）只能由 MPSS 侧写；APPS 离线写不了。`+4`/`+8` 虽然 APPS-owned，但只有写入 + kick 后被 peer 响应才算"链路活"，而该受控写实验已 5 次观测失败并永久封存（§9.29/9.34/9.39）。
- 本轮 aop-keepon 已在**最佳硬件态**（PIL 全成功、设备稳定、无 PORT CLOSED、args-safe 1018B）测到全 0，§9.103:1207-1208 判 FAIL 关闭。修 AOP off -57 不会改变 ctrl（§9.103:1208）。

### 4.3 最小可离线推进项 vs 必须真机 discovery

**能离线交付的（判据 + 交付物），只有"固化/交接"级：**

1. **本文**（判据语义、所有权、全 0 含义、伪阳性清单），交付物 = `GLINK-CTRL-ZERO-ROOTCAUSE.md`。判据：所有结论可追到本文列出的路径+行号。
2. **修正 `PicassoGlinkProbe.h:136-141` 的所有权注释**（与 `PicassoGlink.cpp:30/48/664/702` 对齐），并加一条 host 断言 "全 0 ctrl → sendReady=1 是几何假阳性"。判据：host 测试在 ctrl 置 0 时仍断言 `sendReady=1 && valid=1`，注释与 §9.22:465 一致。**这是纯文档/测试级，不改变 FAIL 结论。**
3. 已有 fail-closed checker `judge_geometry.py`（§9.103:1205、§9.1151）保持原样：PASS 只认 id=478/valid=1/ptrValid=1/stable=1 的 ctrl 非零。

**必须真机 discovery 的（离线不可得）：**

- QMI WLFW 的 **node/port/service** 是运行时分配，静态不可得；`SOURCE-PIN.md:43` 与 `PASS-BRANCH-IPCRTR-PLAN.md:97` 明确禁止硬编码（180 是 servreg/PD 域 instance，**不是** WLFW QMI instance）。
- `0x45` / instance 只是二手候选（`SOURCE-PIN.md:16`、`WIFI-CLOSEOUT-PLAN.md:47`），离线继续写=投机代码（`WIFI-CLOSEOUT-PLAN.md:51-53`）。
- BDF id 只能从真机 WLFW CAP_RESP 取，不可按 board-id 猜（`WIFI-CLOSEOUT-PLAN.md:130`）。
- 链路活性判别需要受控写 + 可靠观测；本环境 5 次观测失败属环境约束（§9.39:673），重启需"本质不同新方案 + 真实成功概率 + 写死判据"（`WIFI-CLOSEOUT-PLAN.md:153-154`）。

**总判**：离线能做的协议骨架已做到状态机级（§9.40，`WIFI-CLOSEOUT-PLAN.md:43-47`），**没有任何离线动作能让有效 desc 的 ctrl 变非零**。三把重启钥匙中固件已闭环，剩下两把（真机 discovery、可靠 GLINK 观测）离线不可得。维持 FAIL / 关闭，资产留档待 trigger。

---

## 5. 给下一 session 的交接要点

- 不要再把 `sendReady=1` 当链路活证据：它是零值通过几何校验的必然（`PicassoGlinkProbe.h:144-152`）。
- 不要再用"任意 desc ctrl 非零"当 PASS：`id=605` 残留值会假阳性（`WIFI-EVIDENCE-MATRIX.md:87-92`；LOG:1271）。
- 不要把 `PicassoGlinkProbe.h:136-141` 当所有权依据；用 `PicassoGlink.cpp:30/48/664/702` + `BRINGUP_STATE.md:465`。
- 不要说"GLINK ctrl 上游 struct 已 pin"：本机只有 QMI 蓝本，无 GLINK ring 头（§1.3）。
- peerPolls=933 已是"真没起"的一手结论；不要再改 sleep/deadline/poll 间隔追这个问题（§9.104:1215）。
- 本文只是资产交接，不改变 §9.103 FAIL。
