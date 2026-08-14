# V6 审计整改施工图（2026-07-06）

> **来源**：2026-07-06 对 dev-flow v5/v6 的 18 阶段人在回路诊断（10-agent workflow：拆解→4视角诊断→对抗裁决，24 条裁决 16 成立/6 合并/2 补盲区/0 否决）。诊断可视化见会话内 Artifact。
> **方案（PM 2026-07-06 拍板）**：🎯 v6 上全套（桶 A/B/C + 2 盲区 + v6 特有）；v5 只修 3 个纯 bug（不做增量）。
> **核心判断**：流程问题基本不是"缺人工审查"，而是"该交工具/客观证据的技术判断塞给了 PM 走过场，或交给同源 AI 自审有放水风险"。整改主轴 = 把技术判断从人/同源 AI 移到确定性工具，人工点只保业务+意图+不可逆。

## 施工纪律（所有 agent 必守）
1. **外科手术**：先 Read 目标文件，只改本清单点名的语义，锚点自己在文件里定位；保持既有中文/emoji/表格风格，不顺手重排无关段落。
2. **PM 视角**：对 PM 暴露的表述用业务名，禁止裸 Phase 编号堆砌。
3. **降级路径**：新增的工具/门禁都写清"未装/不可用→降级"。
4. **改完自检**：每条改动对应一个可验证结果（见各条"验收"）。

## 跨文件共享定义（多个 agent 引用，必须一致）
- **R5 红线（新增）** = 「意图/规格歧义」：夜间自治中，若 ①GAN spec-debate 判 PRD 存在伪需求/边界缺失/AC 自相矛盾达 critical，或 ②实现时发现 PRD 字面与架构现状根本冲突、需臆测 PM 意图，或 ③同一 AC 被返工≥2 次疑意图偏差 → **escalate 叫醒 PM，不自行选一种解读推进**。红线编号统一用 **R5**。
- **决策分级机制** = `autonomous-decisions.md` 每条决策打 `[CRITICAL]` 或 `[routine]`：CRITICAL（方向/架构选择/退化放行/意图臆测/安全相关）在早晨复盘**强制置顶必看**，routine 默认折叠。取代"15-35 条全压一个出口靠人眼扫"。
- **异步确认契约** = 所有"异步推 PM"的点统一：①默认 **"PM 沉默即继续"**；②合并进**单一 morning-digest 批量呈现**，不散点实时推。夜间不因等 PM 阻塞。
- **可重放验收证据** = feature-ledger.json 每条 AC 标 `passing` 必须附 `evidence` 字段（通过的测试 id / 真实 API 响应快照路径 / Playwright 断言 id）；无证据不许自动标 passing，降级为待早晨复盘抽查。

---

## v6 改动清单（全套）

### 组 W1 — 机制核心：`reference/risk-fast-lane.md` + `reference/escalation-redlines.md` + `gates.md`
- **[桶A·P0] 意图清晰度轴**（risk-fast-lane.md）：Step 0 分级现有 SIZE/RISK 两轴，**加第三正交轴 Clarity（意图清晰度）**。判据：需求表述含歧义/多种合理解读/关键约束未言明 → 即使 XS/Risk=⚪ 也**保留一次极轻意图确认**（一句话复述 + AskUserQuestion 2 选项），不升级整个 lane、只加这一卡点。保守默认：拿不准就问。
- **[桶A·P0 / 桶C] R5 红线 + R2 修复**（escalation-redlines.md + gates.md 同步）：①新增 **R5 意图/规格歧义**（定义见上）；②**修 R2 双源 bug**：gates.md 与 escalation-redlines.md 对 R2 阈值统一（当前 `≥3` vs `>3` 打架），SSOT 收敛到一处，另一处引用；③R2 阈值**按 RISK 分级**：Risk=✅（钱/认证/数据完整性/合规）降为 `must-fix≥1 或 CVSS≥7` 即 escalate，Risk=⚪ 维持原阈值。
- **[桶B·P1] Karpathy 自检移出 PM 关卡**（gates.md）：PRD 关卡 Step 2.5 现让 PM 勾选 Simplicity/Surgical/Goal 三条技术自洽性——**删除 PM 勾选，改由 PRD 双轮 GAN 覆盖**；PM 表只留"意图对齐"部分（这是不是我想要的）。
- **验收**：三轴分级在 risk-fast-lane 有 Clarity 判据；escalation-redlines 有 R1-R5 五条且 R2 单源+RISK 分级；gates.md 的 PM 关卡清单不再含技术自检勾选项。

### 组 W2 — 前段：`phases/01-clarify.md` + `phases/02-prd.md` + `phases/02.5-brainstorm.md`
- **[桶A·P0] 意图歧义探针**（01-clarify.md）：Step 0/Step 1 复述后加判定——若需求存在歧义/多解读，触发 Clarity 轴的极轻确认（呼应 W1 的 risk-fast-lane 三轴）。与已有 Step 4.5 盲区探针区分：4.5 挖④真盲区，本处挖"②③意图没说清"。
- **[桶B·P1] Karpathy 自检移出**（02-prd.md）：PRD 关卡呈现给 PM 的自检表**去掉技术三条**（Simplicity/Surgical/Goal），这些由本 phase 已有的双轮 GAN（尤其 spec-debate 轮）覆盖；PM 关卡只留意图对齐。spec-debate 轮补一句：判出 critical 级伪需求/边界缺失/AC 矛盾 → 触发 R5。
- **[桶C·v6] 2.5 退化路径标记**（02.5-brainstorm.md）：GAN 判"方案差异不足"超 2 次自动选 Top1 时，**不静默**——标记为 `[CRITICAL]` 写入 autonomous-decisions.md（呼应决策分级），升级为早晨复盘必看项。
- **验收**：01-clarify 有意图歧义触发逻辑；02-prd PM 表无技术三条、spec-debate 接 R5；02.5 退化路径标 CRITICAL。

### 组 W3 — 设计段：`phases/03-impact.md` + `phases/04-architecture-and-api.md` + `phases/05-interface-design.md` + `phases/05.9-compress.md`
- **[桶B·P1] ADR 加轻门禁**（03-impact.md）：ADR 产出目前无对抗审无门禁。加：①确定性校验——ADR 里标注的 dependency-cruiser 门禁规则**可解析性自检**（规则写出来能被 dep-cruiser 解析）；②只对**非显然架构决策**跑一轮轻 GAN（显然决策不跑，省 token）。
- **[桶B·P1·v6] Phase 4 去重**（04-architecture-and-api.md）：把架构边界/循环依赖/schema 这类**有硬规则的检查从 §1 大架构 GAN 剥出**，声明"由 Phase 10 L3.5 dependency-cruiser 确定性判定"；Phase 4 GAN 只留选型合理性/隐性耦合这类概率判断。避免同一检查 GAN 概率审一遍、L3.5 又确定性跑一遍的顺序颠倒。
- **[桶A·P1] UX 方向挂早晨复盘**（05-interface-design.md）：UX 方向（IA 贴不贴用户心智）现在只靠 PM 主动打断。改：Phase 5 出低保真线框后，产出"低保真快照 + 3 行 UX 方向摘要"**固定纳入早晨复盘清单**（异步、沉默即继续）。WCAG/Nielsen 确定性 checklist 保持不动。
- **[桶B·P1·v6] constitution 不变量对账**（05.9-compress.md）：压缩产出 constitution.md 后，对其中**架构不变量 + 7 红线两段**加确定性回归对账——grep 校验每条上游 ADR 决策/红线在 constitution 有对应条目，缺失即 `COMPRESS-ERROR` 标 R3。不对全文跑 GAN（机械工序），只护被下游放大引用的不变量子集。
- **验收**：03 有 ADR 门禁自检+非显然决策轻GAN；04 声明边界检查归 L3.5、GAN 收窄；05 UX 摘要进复盘清单；05.9 有 constitution 不变量对账。

### 组 W4 — 实施段：`phases/06-tasks.md` + `phases/07-implement.md`
- **[桶C·P1] 删假关卡标签**（06-tasks.md）：删掉/改写"这是第三个 PM 关卡"（名不副实），正名为"Autonomous 自治 + 异常标记"。真正该 PM 拍板的**任务范围/优先级**并入早晨复盘一条（deadline/优先级属业务判断；任务数/工时 PM 判不了，不塞）。
- **[桶B·v6] Phase 6 GAN 去重**（06-tasks.md）：AC 全覆盖/无幽灵任务/依赖无环由 v6 已有的 Phase 6.5 覆盖矩阵确定性判定，**Phase 6 GAN 收窄**到只审工程判断（拆解粒度/兜底任务完整性），去掉与 6.5 重叠的覆盖维度。
- **[桶B·P0] 可重放验收证据**（07-implement.md）：feature-ledger 标 passing 必须附 `evidence`（定义见上）；无证据不许自动标 passing，降级待早晨复盘抽查。弱化"同源 GAN 自己判自己过就改账本"的四合一闭环。
- **验收**：06 无"第三个 PM 关卡"字样、Phase 6 GAN 收窄、任务范围进复盘；07 feature-ledger 有 evidence 强制。

### 组 W5 — 审查验收段：`phases/09-review.md` + `phases/10-verify.md` + `phases/11.5-sync.md`
- **[桶B·P1] 安全审接确定性工具**（09-review.md）：3 路审查的**安全审这一路**优先接确定性/半确定性（本机 security-review 命令 + 依赖 CVE 扫描 + secret grep），能被规则判定的安全项从同源 LLM 自审移到工具层，LLM 只补语义判断（如 prompt-injection）。明确"3 路一致 ≠ 已充分审查"。安全审出现 CVSS≥7 且 Risk=✅ → 联动 R2 escalate。
- **[桶B·P1] 可重放证据校验**（10-verify.md）：L1 契约验收改为**校验 feature-ledger 每条 evidence 可重放**（跑通测试/重放 API 快照），而非信任 status 字段；无证据的 AC 不算通过。
- **[桶B·v6] L3.5 承接 Phase 4 剥出的边界检查**（10-verify.md）：确认 L3.5 dependency-cruiser 是架构边界/循环依赖的**唯一确定性判定点**（与 W3 的 Phase 4 去重对接）。
- **[桶C·v6] archive 前核对**（11.5-sync.md）：openspec archive 合并进 specs/ 真相源前（半可逆、污染后续基线），机器核对该 delta 对应功能**已通过 Phase 10 验收 + Phase 12 已建 PR**，否则不合并。纯确定性判定。
- **验收**：09 安全审接工具+联动R2；10 L1 校验 evidence 可重放、L3.5 承接边界检查；11.5 archive 前置核对。

### 组 W6 — 收尾段：`phases/12-version-git.md` + `phases/12.5-morning-review.md` + `phases/13-autopilot-handoff.md`
- **[桶A·P1] feature PR 不在关卡前自动合 main**（12-version-git.md）：现在 feature PR 在早晨复盘前就自动 squash merge 进 main（半不可逆）。改：**自治只到建 feature PR + Release PR 为止**，合并进 main 归早晨复盘 PM 拍板之后触发（或 feature PR 先合进受保护的非 main 集成分支）。首次建 private repo 保持自动（可删成本低）。
- **[桶B/C·P1·v6] 早晨复盘减负 + 账本硬卡**（12.5-morning-review.md）：①feature-ledger **三项全绿升为 merge 硬前置**（机器可判事实，不靠 PM 自觉核对；带显式 override 留痕）；②去掉"Karpathy 违规能否接受""should-fix 逐条"这类 PM 审不了的过度审，折叠为可选展开（超阈值才红线高亮）；③纳入 W3 的 UX 方向摘要 + W5 的安全项 + 决策分级 CRITICAL 置顶；④保留现有 review 深度路由（全绿可直接 merge）不推翻。目标：PM 只做"值不值得发版"的业务判断。
- **[桶A·P1] Autopilot 选题否决窗口**（13-autopilot-handoff.md）：Autopilot 自动选题（业务方向该 PM 定）现只有被动急停。加：选定题目、进 Phase 1 前经 morning-digest 推给 PM 一个**否决窗口（默认继续、PM 可一键 KILL）**。安全刹车状态机加确定性单测（兜底不靠自评）。
- **验收**：12 feature PR 不自动合 main；12.5 账本硬卡+减负+CRITICAL置顶+UX/安全纳入；13 选题否决窗口。

### 组 W7 — GAN 引擎：`gan-engine/role-router.md` + `gan-engine/quality-redlines.md`
- **[桶C·P1] fail-loud**（role-router.md）：①未匹配 task_type 时**不静默 fallback 到 prd-writing 维度**（用错维度审=假装审过更危险）——改为标 WARN 用最严 code-task 维度，Risk=✅ 任务直接阻塞等确认；②perspective 视角文件缺失（如 owasp-llm 丢失）**不静默跳过**——若缺的是 security/owasp 类关键视角且 Risk=✅，升级 escalate 或 autonomous-decisions 高亮 CRITICAL。
- **[桶B·P1] 硬判红线下沉标注**（quality-redlines.md）：R1 占位符/TODO、R6 icon、R7 版本比对是可 grep/eslint 硬判的——标注"**由 Phase 10 L3 exit code 确定性阻塞**，GAN reviewer 不再概率审这几条"（减误报、提速）；GAN 只留 R2/R3/R5 类语义判断。
- **验收**：role-router 有 fail-loud（WARN/阻塞/CRITICAL）；quality-redlines 标注 R1/R6/R7 下沉 L3。

### 组 W8 — 夜间机制：`night-mode.md` + `autopilot/templates/morning-digest.md`
- **[盲区1·P0] 决策分级**（night-mode.md）：实现"决策分级机制"（定义见上）——autonomous-decisions.md 每条打 CRITICAL/routine，CRITICAL 强制早晨复盘置顶必看，routine 默认折叠。取代"全压一个出口靠人眼扫"。
- **[盲区2·P1] 异步确认契约**（night-mode.md + morning-digest.md）：落地"异步确认契约"（定义见上）——所有异步 PM 点默认"沉默即继续"，合并进单一 morning-digest 批量呈现。morning-digest 模板加分区：CRITICAL 决策 / 否决窗口（Autopilot 选题、UX 方向）/ 例行折叠。
- **验收**：night-mode 有决策分级 + 异步契约；morning-digest 模板有 CRITICAL/否决窗口/折叠三区。

---

## v5 改动清单（只修 3 个纯 bug，不做增量）
`dev-flow-standard` 对应文件：
- **bug1 R2 双源统一**（gates.md + reference/escalation-redlines.md）：消除 `≥3` vs `>3` 不一致，SSOT 收敛。**不做 RISK 分级**（那是 v6 增量）。
- **bug2 删假关卡标签**（phases/06-tasks.md）：删/改"这是第三个 PM 关卡"，正名"Autonomous 自治 + 异常标记"。
- **bug3 role-router fail-loud**（gan-engine/role-router.md）：未匹配 task_type 不静默用 prd-writing 维度（改标 WARN/最严维度）；关键视角文件缺失不静默跳过（标高亮）。
- **验收**：v5 三处 bug 修复，其余一律不动（保持稳定版定位）。

---

## 变更记录
- 本次整改后，各 phase 文件顶部涉及的"控制方式"已从"人/同源AI"向"确定性工具+客观证据"迁移；人工点净变化 = 桶A 加 3 处极轻意图/方向点，桶B 移出若干 PM 审不了的技术勾选，净效果 PM 负担下降、把关可靠性上升。
- v5/v6 从此在"审查手段配置"上分叉：v5 = 原设计 + 3 bug 修复；v6 = 全套整改。下次 v6 验证有效后再决定 backport 哪些到 v5。
