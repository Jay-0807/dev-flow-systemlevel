# 🤖 Autopilot 回流

> 内部编号：Phase 13
> 模式：🤖 Autonomous（仅 autopilot 触发时跑）
> 用途：写 run-history.jsonl + state.json update，回流给 Autopilot 模式

> **作用**：主流水线 Phase 12 完成 + Phase 12.5 PM 复盘后，把"本轮结果"反馈给 autopilot 唤醒循环。这是 autopilot Sibling Cycle 的接口点。
> **触发**：Phase 12.5 PM 选 ✅ merge 或 ⏸ 推下夜或 ❌ 重做 时。

---

## 工作流（4 步）

### Step 1：判断本轮是否 autopilot-triggered

读 `iteration-vault/00-intake.md`：
- 如含 `autopilot_metadata` 段 → 是 autopilot-triggered，进 Step 2
- 否则 → PM 主动提的迭代，本 phase 不做事，直接结束

### Step 2：写 run-history 记录

追加一行到 `~/.autopilot/run-history.jsonl`：

```json
{
  "candidate_id": "<from 00-intake.md>",
  "started_at": "<from 00-intake.md autopilot_metadata.triggered_at>",
  "ended_at": "<now>",
  "duration_hours": <X.X>,
  "outcome": "ok | r1 | r2 | r3 | r4 | infra-err | pm-rejected | pm-postponed",
  "release_pr": "<URL or null>",
  "phase_12_5_decision": "merge | redo | reject | postpone",
  "vault_archived_to": "<path>",
  "decision_count": <K>,
  "warning_decisions": <X>,
  "gan_invocations": <N>,
  "tier_at_time": <1/2/3>
}
```

### Step 3：更新 autopilot state.json

按 Phase 12.5 PM 选项分流：

| Phase 12.5 选项 | state.json 转换 | autopilot 下次行为 |
|---|---|---|
| ✅ merge | state = IDLE | 下次 cron 正常选题 |
| 🔄 redo | state = RUNNING (continue) | 不进 IDLE，继续当前 candidate |
| ❌ 重做 | state = IDLE + candidate 进 7 天 cooldown | 下次 cron 跳过此 candidate |
| ⏸ 推下夜 | state = AWAITING_MORNING_REVIEW（不变）| 下次 PM 回话 |

### Step 4：连续失败检测

读 `run-history.jsonl` 最近 2-3 条：

- 如最近 2 次都 outcome != ok → 降 Tier（3→2→1）
- 如最近 2 次都 outcome != ok → state = KILL_SWITCHED
- 如最近 3 次都 outcome != ok → state = EMERGENCY_STOPPED

写 `~/.autopilot/CONSECUTIVE_FAILURE.md`（如适用）。

---

## 选题否决窗口（v6 审计整改 W6·桶A）

> **背景**：Autopilot 自动选题 = **业务方向该 PM 定**，但过去只有被动急停（KILL switch），PM 直到夜里跑完才知道选了什么题。加一个前置的**否决窗口**：Autopilot 选定题目、进 Phase 1 之前，经 morning-digest 推给 PM 一个否决机会。

**遵循「异步确认契约」**：①默认 **"PM 沉默即继续"**（不阻塞夜间自治）；②合并进**单一 morning-digest 批量呈现**，不散点实时推。

**位置**：本窗口逻辑属于 autopilot Wake-up Loop 的**入口**（选题后、注入 `00-intake.md` 前），与本 phase（出口）配套，因此在此登记契约，实现细节同步 `autopilot/state-machine.md` + `templates/morning-digest.md`：

- Autopilot 选定 candidate 后，把"本次 autopilot 选题 + 一句话理由 + 预估 Tier"写入下一份 `morning-digest`（morning-digest 模板已有"否决窗口"分区）。
- **默认继续**：PM 沉默 → 到点自动进 Phase 1 跑（`state = RUNNING`）。
- **一键 KILL**：PM 在 digest 里对该选题回一句 `KILL` / `否决` → 该 candidate 进 7 天 cooldown（同 ❌ 重做路径），`state = IDLE`，本轮不启动，下次 cron 换题。
- 否决决策写入 `autonomous-decisions.md` 标 `[CRITICAL]`（选题属"方向"级）。

> **降级**：morning-digest 未生成/推送失败（如 digest 模板缺失）→ 不静默直跑，标 WARN 到 `~/.autopilot/CONSECUTIVE_FAILURE.md` 同目录的 `SELECTION-WARN.md`，Risk=✅ 选题（触及钱/认证/数据完整性/合规方向）**默认不启动、等 PM 明确放行**（保守默认），其余 Risk=⚪ 维持"沉默即继续"。

---

## 安全刹车确定性单测（v6 审计整改 W6·桶A）

> **背景**：Step 4 的连续失败检测 + KILL/EMERGENCY 状态机是**兜底机制**，不能只靠 skill 自评"我判对了"。为状态转换加**确定性单测**，明确输入→期望状态，可脱离 LLM 判定重放。

单测覆盖 Step 4 状态机（与 `autopilot/safety-brakes.md` L6 的 outcome 类型同源），固定用例：

| 用例 | 输入（run-history 最近 N 条 outcome） | 期望 state / Tier |
|---|---|---|
| T1 正常 | `[ok, ok]` | RUNNING，Tier 不变 |
| T2 单次失败不降级 | `[ok, r2]` | RUNNING，Tier 不变 |
| T3 连 2 失败降 Tier + KILL | `[r2, r3]` | Tier 降一档（3→2→1）且 state = KILL_SWITCHED |
| T4 连 3 失败急停 | `[r1, r2, r3]` | state = EMERGENCY_STOPPED |
| T5 边界：不足 2 条历史 | `[ok]` | RUNNING（样本不足不触发降级）|
| T6 混合非 ok 类型 | `[infra-err, pm-rejected]` | 连 2 非 ok → KILL_SWITCHED（`outcome != ok` 判据含 infra-err/pm-rejected）|

**判定规则**：
- 这些是**确定性断言**（给定输入→唯一期望输出），不走 LLM 概率判断；每次改 Step 4 阈值/outcome 类型都必须先过这组单测。
- 单测文件建议落 `autopilot/tests/safety-brakes.test.*`（技术栈相应格式），CI 里跑；**未接 CI 时降级**：至少在本 phase 每次跑 Step 4 前，主线程按上表逐条自查一遍状态机输出，不一致即标 R3（漂移）阻塞回流。

---

## 输入

- `iteration-vault/00-intake.md`（判断 autopilot-triggered）
- `iteration-vault/12.5-morning-review.md`（PM 选项）
- `iteration-vault/12-release.md`（Release PR URL）
- `iteration-vault/autonomous-decisions.md`（决策数）

## 产出

- `~/.autopilot/run-history.jsonl`（append 一行）
- `~/.autopilot/state.json`（update）
- `~/.autopilot/CONSECUTIVE_FAILURE.md`（如适用）
- `~/.autopilot/SELECTION-WARN.md`（选题否决窗口降级时，如适用）
- 触发 `templates/morning-digest.md` 生成（如适用，写到 `~/.autopilot/morning-digest-<date>.md`；含选题否决窗口分区）

## 失败回退

- `run-history.jsonl` 写不进 → 写到 vault `13-autopilot-handoff.error.md`，下次唤醒重试
- state.json 更新失败 → 同上

---

## 与 autopilot 的契约

本 phase 是 autopilot Sibling Cycle 的"出口"：

```
Autopilot Wake-up Loop
   ↓ (注入 00-intake.md)
Main Pipeline (Phase 0 → 12 → 12.5)
   ↓ (PM 复盘)
Phase 13 Autopilot Handoff  ← 本文件
   ↓ (回流 run-history.jsonl + state.json)
Autopilot Wake-up Loop（下次 cron 启动时读 run-history）
```

---

## 维护备忘

- run-history 字段升级时同步 autopilot/state-machine.md
- outcome 类型新增时同步 safety-brakes.md L6 **+ 本文件"安全刹车确定性单测"用例表**（新 outcome 类型要补一条断言）
- Phase 12.5 选项新增时同步本文件 Step 3 表
- 选题否决窗口逻辑改动时同步 autopilot/state-machine.md（入口）+ templates/morning-digest.md（否决窗口分区）
