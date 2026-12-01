# 剩余线路全面盘点与逐条裁决（独立评审）

> 任务：回答用户"没有其他线路了吗"。**只读评审**：未改任何生产代码、未 boot、未联系用户。
> 评审人：general-purpose-1（reasoning）。日期：2026-12-01。
> 依据：`BRINGUP_STATE.md`（下称 `§9.x` 均指此文件行号）、`WIFI-CLOSEOUT-PLAN.md`、`GLINK-CTRL-ZERO-ROOTCAUSE.md`、`HANDOFF.md`、`WIFI-EVIDENCE-MATRIX.md`、GitHub API 一手（RC=200）、session memory 一手。
> 所有结论带路径/行号，可复现；不采信口头声明。

---

## 0. 一句话结论

**当前没有能立即实质推进、且有真实成功概率的线路——WiFi 重启、Q2 V2、原厂 Android 抓包、上游作者四条全部卡在明确未满足的门槛。诚实的说法是"当前没有，但门留着"。**

唯一现在值得做的，不是"再找一条线路碰运气"，而是把一个**已 prescribe、但从未执行的离线零风险动作**补上：Q2 V2「零不可逆」就绪预检（§WIFI-CLOSEOUT-PLAN.md:201-224）——它不改变任何 NO-GO 结论，只把"留着的门"做成可验证的门槛（详见 §5）。

---

## 1. 总表

| 线路 | 现状证据（路径/行号） | 重启/推进门槛 | 定性 | 现在是否值得投入 |
|---|---|---|---|---|
| **1. WiFi 重启** | §9.103:1203-1209 唯一 boot FAIL：有效 desc `id=478 valid=1 ctrl=00000000` 全0、等满10s、`item435 valid=0`、WLFW零上线；§9.104:1211-1217 "测太早"怀疑被证伪；§9.105:1219-1225 + `GLINK-CTRL-ZERO-ROOTCAUSE.md:133-153` **离线无法让有效 desc ctrl 变非零** | `WIFI-CLOSEOUT-PLAN.md:151-183`：①真机 discovery node/port/service ②live RFSA/PDR 或本质不同新方案 + 写死判据；固件那把已闭环（§9.12:361 / §9.87:1098） | **已穷尽（当前条件集）** | **否**。args修复/Linux绕行只解工程阻塞、不补钥匙（§2.1） |
| **2. Q2 装 App V2** | §9.52:767-773 V1 CI 出包成功（cdhash `48e1a3bb462b…`、262,740B、三产物）；§9.53:775-784 V2 **NO-GO**：回滚须 flash userdata 违反红线、收益仅一图标、资产不对等；复议三条件全部未满足（§9.53:783） | 三选一：①所有者书面接受不可逆 Data 写且接受上限一图标；②出现无需 flash userdata 的 Data 快照/恢复路径；③网络/FairPlay 墙变化（更高价值目标） | **有条件（三条件未满足→当前 NO-GO）** | **否**（不重开 V2）。可做的只有离线预检（§5），不是推进 V2 |
| **3. 原厂 Android 抓 WLFW wire（B′）** | §9.62:866-875 翻转为"唯一有条件值得做"但价值=协议蓝本、对修 WiFi=0%；§9.63:877-882 数据安全 GATE 未过暂 NO-GO；§9.65:900 翻转可走；§9.66:903-908 **实测失败**：stock Android 未到 adb、设备从 USB 消失、用户物理重启回 iOS（无损害） | §9.64:892 复议三条件：①ramdisk 解包重认且安全 GATE 全绿 ②用户书面授权 TWRP dd 写回 userdata ③出现比协议蓝本更高价值目标——三条全未满足；且 §9.66 后无任何后续裁决（§9.67+ 转 QRTR/离线） | **已穷尽（当前设备）** | **否**。Linux build 绕行只解决我们 XNU 镜像的 macOS runner 死锁，与 stock Android 能否启动无关（两者不同构建链）；换镜像不触及失败根因（userdata 文件系统不兼容，§9.66:907） |
| **4. 上游作者进展** | §9.106:1231 / §9.107:1233-1236 全 GitHub API 一手：pushed_at **仍 2026-11-21**、main-ios16 最新 `a8916c9f`(11-19, PR#25)、6 分支无一 wifi/wlan；唯一晚于 11-19 的 feat/debug@6eabb8cb(11-21) diff 仅 Data seed 参数校验，不碰 GLINK/WLFW；issue#22 自 11-13 未更新（"wifi doesn't work"）；fork `tangpeiyao123` 自 11-10 无提交。§9.83:1066 判 **DEAD_WAIT**（承诺粒度只到 WLAN/MSA 常量，不匹配数周 bring-up） | 上游出现 GLINK/IPCRTR/WLFW 上线栈或 WiFi 初始化代码级修复 | **已穷尽（等=死等）** | **否**。我方独立 API 复核与 §9.107 完全一致，无新可借鉴方案 |
| **5. 音频/没声音线** | **已于 11-22 闭环**：`memory/2026-11-18.md:225-231` 根因 = `adsp.b00` SHA256 与写死 profile 不符（error=-8，在 PAS/TZ 之前），非 SCM/TZ；用设备 modem.img 重生成 profile → `memory/2026-11-18.md:255-267` 三项合一真机验证成功（validated=1/pas=1/ready=1、glink_error=0、用户实机确认有声音）；`memory/2026-11-25.md:192` 用户纠正"**音频一直正常**"。`feature-roadmap.md:128-133`/`report-wifi-audio-port.md:93-97` 证明音频与 WiFi 共用 PIL+SMEM+GLINK 平台基座 | 无遗留开放项。注意：ADSP edge GLINK 已通、MPSS edge GLINK 未通（不同子系统/边），**修音频不构成 WiFi 捷径** | **已闭环/已穷尽** | **否**。独立于 WiFi/Q2 且有真实价值，但价值已兑现、无需再投入；把"音频通"类比为"WiFi 也有望"是错误推理（§9.106:1230） |
| **6. 其它候选** | 蓝牙联网/USB网口 §8.1:183-188 否决；爱思/TrollStore/降级/改USB §8.2-8.4 否决；持久化已解决（§9.65:897 seed/UUID 构建期可复现、L1 复现包已交付 §9.70:940-948）；桌面增强 PR#23 已 11-14 merge（GitHub API `pulls/23` merged_at=2026-11-14T14:48:28Z），我方 known-good 已含；B″第二台设备 §9.62:874 / §9.69:930-948 需用户提供同型号解锁机，未启动 | 第二台设备（B″/L2）：用户须提供已解锁同型号 K30i | **已否决 / 有条件（仅第二台设备）** | **否**（无新硬件）；若用户提供第二台机，属新条件而非"现有线路" |

---

## 2. 逐条裁决详述

### 2.1 WiFi 重启：args 修复/Linux 绕行/ctrl 全0 是否改变门槛？——**不改变**

- **args 超限修复（§9.98:1168-1172 / §9.99:1174-1179）**与 **Linux runner 绕行（§9.100-9.102:1181-1201）**是**上机工程能力**的修复：前者解 `Bad Buffer Size`（1042B 超 DarwinBoot 1024B 硬限，kernel 从未加载 → 两次 HOST_OPEN_FAILED 的真正根因，§9.96:1155-1161、§9.98:1169），后者解 macOS runner 连续 6 次排队取消（§9.100:1184、§9.101:1187-1194）。
- 二者让"能稳定产镜像并拿到一手失败证据"成为现实，但**没有补上任何一把重启钥匙**。证据：修好后的 args-safe 镜像唯一 boot（§9.103:1204）在最佳硬件态（PIL 全成功、设备稳定、cmd6 几何已打印）仍判 FAIL——有效 desc ctrl 恒全0、item435 valid=0、WLFW/QRTR 零上线。
- **§9.105 + GLINK-CTRL-ZERO-ROOTCAUSE.md:133-153 明确**：ctrl 四元组中 `+0 TX tail`/`+12 RX head` 由 MPSS 写，APPS 离线写不了；`+4`/`+8` 虽 APPS-owned，但只有"写入+kick 后被 peer 响应"才算链路活，而该受控写实验已 5 次观测失败永久封存（§9.29/9.34/9.39）。**"没有任何离线动作能让有效 desc 的 ctrl 变非零"**（GLINK 文档:153）。
- `sendReady=1` 是零值通过几何校验的必然（`PicassoGlinkProbe.h:144-152`），不是链路活证据；`id=605 ctrl=00000001` 是无效残留（WIFI-EVIDENCE-MATRIX.md:83-89），判据已正确排除（§9.103:1205-1206）。
- **裁决**：重启门槛仍是 `WIFI-CLOSEOUT-PLAN.md:156-168` 的三钥匙 + 加载链工程实体。§9.98-9.105 只把"观测层不可达"这个 INVALID 类阻塞消除了，把结论从"观测不到"升级为"一手 FAIL"——这是收敛证据，**不是新线路**。

### 2.2 Q2 V2：三条复议条件当前是否满足？——**一条都不满足**

| 复议条件（§9.53:783） | 当前状态 | 证据 |
|---|---|---|
| ① 所有者明确接受不可逆 Data 写且接受上限仅一图标 | **未满足**。§9.53:780-781 据此判 NO-GO；§9.65:900 仅"Q2 V2 可复议但非优先"，用户从未书面接受为一图标写坏唯一桌面 | §9.53:775-784、§9.65:900 |
| ② 出现无需 flash userdata 的 Data 快照/恢复路径 | **未满足**。§9.53:778 确证恢复唯一路径是刷 userdata（`fastboot -w`/`flash_all`），与红线冲突；§9.64:889 "备份给了能写回去的错觉但没给安全验证路径" | §9.53:778、§9.64:886-890 |
| ③ 出现比"一个图标"更高价值的目标（网络/FairPlay 墙变化） | **未满足**。网络仍 `e00002c2`、FairPlay/SE 三堵硬墙未动（§8.1-8.3、§9.53:779） | §9.53:779、§8.1:175 |

- V1 出包资产现状：CI run `46252104928`/`46252115515` 三产物（boot.img 62,177,099B、data-seed 1,278,489B、signed-media 26,379,949B，§9.52:769）全绿产出，远端 tip `q2/app-prototype@17f152d`（§9.52:772）。本地有完整 App 构建证据（`<WORKSPACE>/gpu/q2-wt/out/app-final.json:7` 等，cdhash 全值 `48e1a3bb462b577caf4232b23e715035c415458b`）。
- **但 `<WORKSPACE>/backup/versions/v1-merged/Q2-V2-READINESS.md` 至今不存在**——§WIFI-CLOSEOUT-PLAN.md:201-224 prescribe 的"零不可逆就绪预检"从未执行（见 §5）。
- **裁决**：V2 维持 NO-GO；"V1 出包即终点"（§9.53 标题）成立。

### 2.3 B′ 原厂 Android 抓包：有无后续？Linux build 绕行/换镜像值得再试吗？——**无后续，不值得**

- §9.65:900 翻转 NO-GO→可走、§9.66:903-908 唯一尝试失败：stock Android boot 命令 OKAY 但未到 adb（等 4+ 分钟）、设备从 USB 消失，用户物理重启回 iOS，无持久损害。
- **§9.66 之后无任何后续裁决**：§9.67 起转 QRTR 判据/阶段1离线/2b/keepAopOn/几何前移，全部是 XNU/iOS 侧实验；B′ 被静默搁置，从未以"换镜像再试"重开。§9.62:874 早已记 B″第二台设备"需用户有同款 stock Android 机"当时否决。
- **换镜像/Linux build 绕行无效**：失败根因是 "stock Android boot + 当前 iOS 布局的 userdata 无法直接启动"（§9.66:907），是文件系统/布局不兼容，不是 XNU 镜像或 macOS runner 问题。Linux build 绕行（`build-kernel-linux.yml`、`PICASSO_COMPOSE_PARENT_OK=1`，§9.101）只服务我们的 XNU compose，与 stock Android 启动无关。
- §9.63:879 另记 ramdisk 头 `8c303dfe` 非 gzip magic `1f8b`，数据安全复包前提也不成立；§9.64:892 复议三条件全未满足。
- **裁决**：已穷尽（当前设备）。仅当用户提供第二台同型号解锁机（B″/L2，§9.69:930-948）才构成新条件；即便如此，§9.62:871 明言抓包价值=协议蓝本、**对修 WiFi=0%**。

### 2.4 上游作者：独立 API 复核结果

我方独立调用 GitHub API（均 RC=200）：
- `GET /repos/YinCQL/UniXNU-picasso`：`pushed_at=2026-11-21T11:06:23Z`，`default_branch=main-ios16`，`open_issues_count=2`。
- `GET /branches`：6 分支（feat/debug、feat/fix-v1、feat/fix-v2、feat/fix-v3、main-ios16、main-ipados17），**无一含 wifi/wlan 字样**；main-ios16 HEAD=`a8916c9fd0…`（11-19），feat/debug=`6eabb8cb`（11-21，唯一晚于 11-19 的分支）。
- `GET /issues?state=all`：issue#22（WiFi MSA 常量）仍 open、`updated_at=2026-11-13T09:49:03Z`，标题含 "wifi doesn't work"。
- `GET /pulls/23`：`merged_at=2026-11-14T14:48:28Z`（merge `e9ee61c3`）——PR#23 已 merge；故 `memory/2026-11-25.md:330` 的"feat/fix-v1 + draft PR#23 未合入"是**陈旧快照**，已被 API 一手推翻，无遗留未合入桌面体验线。

与 §9.107:1233-1236（另一 agent）结论**完全一致**。§9.83:1066 判 DEAD_WAIT 成立：**无新方案可借鉴**。

### 2.5 音频线：是否独立于 WiFi/Q2、有真实价值？

- **历史价值已兑现**：`memory/2026-11-18.md:225-231` 一手推翻早期"没声音=SCM/TZ 结构性受阻"误判；`error=-8` 来自 `PicassoAdspFirmware.cpp:70` memcmp 固件 SHA256 与写死 profile 不符，在任何 PAS/TZ 调用之前；GPU ZAP PAS 成功证明 PAS/TZ 本机工作。`memory/2026-11-18.md:255-267` 三项合一真机验证：音频 validated=1/pas=1/ready=1/glink_error=0、用户实机确认有声音。`memory/2026-11-25.md:192` 用户纠正"音频一直正常"。
- **独立性有限，不能当 WiFi 捷径**：`feature-roadmap.md:128-133` / `report-wifi-audio-port.md:93-97` 一手——音频走 ADSP PAS id=1 + GLINK(`apr_tal_rpmsg`)，WiFi 走 MPSS PAS id=4 + GLINK(`adsp_qrtr`)，共用 PIL+SMEM+GLINK 平台基座但**不同 edge**。11-22 后 ADSP edge 已通、MPSS edge 仍全0（§9.103），所以"修音频证明 GLINK 可行→WiFi 也有望"是错误类比。§9.106:1230 已记此结论。
- **裁决**：已闭环、无开放项；独立于 WiFi/Q2 但价值已交付，现在投入=0 收益。

### 2.6 其它方向逐一清点

- **蓝牙联网**（§8.1:183-186）：无 BNEP/PAN 实现、内核无网络接口驱动、iOS 只做 NAP 分享方 → 否决。蓝牙音频可用（Redmi Buds 6），但与联网无关。
- **USB 转网口/OTG**（§8.1:188）：DWC3 仅 device mode、零网卡驱动、无 IOUSBHostFamily、job 显式禁用 → 否决（比 WiFi 更难）。
- **爱思装 App / TrollStore / 降级 16.5 / 改 USB VID**（§8.2-8.4）：三链路全缺、iOS 16.7.16 不支持巨魔、SE 硬件缺失、降级不解决入口 → 全否决。
- **持久化**：已解决（§9.65:897 构建期 seed/UUID 可复现；L1 复现包已交付 §9.70:940-948）。L2（第二台真机进桌面）待用户提供，非开放技术线。
- **桌面体验增强**：PR#23（音频/图形/电源）已 merge、我方 known-good 已含（见 §2.4）；无遗留未合入项。
- **结论**：除"第二台设备"这一需新硬件的条件外，**无遗漏的未启动/待命方向**。

---

## 3. 明确回答用户"没有其他线路了吗"

**当前没有能立即实质推进的线路。** 这不是"放弃"，而是四条候选线各自有明确、已固化、可复核的门槛（§1 表）：

- WiFi：钥匙缺两把，且 §9.105 证明离线无法让有效 desc ctrl 变非零；
- Q2 V2：三条复议条件一条不满足，为一图标写坏唯一桌面不值；
- B′：唯一尝试已失败且无后续，换镜像/换构建链不触及失败根因；
- 上游：11-21 后零实质进展，等=死等；
- 音频：已闭环，且不是 WiFi 捷径。

**"不允许放弃"的正确兑现方式**（§9.103:1208、§9.64:889、§9.45:718）：把资产留档、把门槛写死、把"留着的门"做成可验证的契约——**不是反复碰运气 boot，也不是为照顾情绪设计大概率失败的动作**。

---

## 4. 哪些"看起来像线路"但明确不是

1. 修 AOP off -57 再上机：§9.86:1097 收益=0，改变不了 ctrl 全0。
2. 再调 sleep/deadline/poll 间隔：§9.104:1215 已证伪"测太早"，是对错误前提的过度反应。
3. 再试 pstore/ramoops、持久化写结果、stage1 更早触发、pre-timeout liveness：§9.45:714-718 逐条 NO-GO。
4. "观测失败→修通道→重 boot"：§9.93:1139 第二次 INVALID 即永久终点，已用满。
5. 用 Linux build 让 stock Android 启动：构建链不同，无关（§2.3）。

---

## 5. 唯一现在值得做的动作（不是"新线路"，是"把留着的门做成可验证门槛"）

`WIFI-CLOSEOUT-PLAN.md:201-224` 早已 prescribe 一个**离线、零设备风险、有判据、有交付物**的动作，但至今未执行（`Q2-V2-READINESS.md` 不存在）。若要把"门留着"落成可执行资产，这是唯一值得的第一步。

### 精确第一步

1. **拉取 V1 三产物**（CI run `46252104928`/`46252115515`，§9.52:768-772；artifact 未本地留档，需从 CI 下载，注意时效性）：
   ```
   # 用已验证的 CI API/下载链路取 picasso-bootimg-133 / data-seed / signed-media
   # 逐项计算 sha256 并与 §9.52:769 留档（62,177,099 B / 1,278,489 B / 26,379,949 B）及 CI SHA256SUMS 对齐
   ```
2. **写 `<WORKSPACE>/backup/versions/v1-merged/Q2-V2-READINESS.md`**，锁定（§WIFI-CLOSEOUT-PLAN.md:210-215）：
   - 三产物 sha256 与 §9.52 留档一致；
   - q2hello Mach-O kind=2 / cdhash `48e1a3bb462b577caf4232b23e715035c415458b` / 262,740 B 与 trust module 条目一致；
   - 计数 22→23 与 ls-rebuild 12→13 自洽（bt / input-cache / addon_entry / ls-rebuild 四处，§9.46:724-725）；
   - 回滚清单：known-good `054f0d8` seed sha、Data UUID `<DEVICE_UUID>`（§9.13:370）、rollback-manifest **只读校验**。
3. **写 `<WORKSPACE>/gpu/q2-wt/scripts/verify_q2_v2_readiness.py`**（fail-closed，仿 check-q2-app.py 零改基线风格）：
   - **PASS(rc=0)**：所有 sha/kind/cdhash/计数/UUID 断言通过 **且全程零写 Data** → 才允许进入 V2 真机窗口申请；
   - **FAIL(rc=1)**：任一断言不符 → STOP；
   - **INVALID(rc=2)**：产物缺失或无法只读读取 → STOP，不猜值。
4. **交付物**：上述两个文件 + 逐项断言日志与 rc 留档。

### 判据与诚实上限

- 判据：三态自测 PASS/FAIL/INVALID 全过、全程零写 Data、不 boot、不碰设备。
- **上限**：readiness 全绿也**不重开 V2**——复议仍需 §9.53:783 三条件之一（§WIFI-CLOSEOUT-PLAN.md:223-224）。它的价值是"若条件变化，资产可立即、可验证地启动"，不是"创造一个成功概率"。

---

## 6. 证据纪律（给下一 session）

- 不要再把 `sendReady=1` 当链路活证据（GLINK 文档:76-89）；
- 不要用"任意 desc ctrl 非零"当 PASS，`id=605` 残留会假阳性（WIFI-EVIDENCE-MATRIX.md:83-89）；
- 不要把 `memory/2026-11-25.md:330` 的"PR#23 未合入"当真——GitHub API `pulls/23` merged_at=11-14 已推翻；
- 不要把音频已通当作 WiFi GLINK 已通的证据——不同 edge（§2.5）；
- 重启 WiFi 的唯一合法依据仍是 `WIFI-CLOSEOUT-PLAN.md:153-154`：本质不同的新方案 + 真实成功概率 + 写死判据；"用户想试"不是 trigger。
