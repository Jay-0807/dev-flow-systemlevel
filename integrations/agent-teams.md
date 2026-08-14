# Agent Teams 试点手册（⚠️ experimental）

> **来源**：Claude Code 原生 Agent Teams（平台 experimental 功能，2026-07-05 按官方文档 + changelog 核验）。
> **用法**：Phase 7（⌨️ 代码实施）命中试点条件时 Read 本文件，作为**可选执行后端**启用；默认执行后端仍是 wave 子 agent 模式（`phases/07-implement.md`），本文件不改变主流程。
> **核心价值**：把"七条质量红线"从提示词约定升级为 **hook 机器强制**（不达标任务无法标记完成），并让多 teammate 真并行实施。

---

## ⚠️ 0. experimental 风险声明（必读，放最前）

| 事实 | 含义 |
|---|---|
| Agent Teams 整体标注 **experimental** | 任何版本升级都可能破坏本手册的操作步骤 |
| **v2.1.178 曾移除 TeamCreate / TeamDelete 工具**（破坏性变更实锤） | 不要把流程写死在具体工具名上 |
| `team_name` 字段已 **deprecated** | 新配置勿再使用该字段 |

**绑定纪律：浅绑定。** 本 skill 的一切状态工件（beads 任务图 / feature-ledger.json / failed-attempts.md / vault 文档）都**外置于 Agent Teams 之外**——Agent Teams 只是执行壳。任何一步坏了（启用失败 / 工具被移除 / 团队中途损坏）→ **立即退回 wave 子 agent 模式**，从 `bd ready` 续跑，零工件损失。

---

## 1. 何时用（试点条件）

满足**任一**才启用，否则一律走默认 wave 子 agent 模式：

- PM 显式要求（"用 Agent Teams 跑"）；
- 本次迭代任务数 **≥15 且模块边界清晰**（每 teammate 能独占一片文件，互不写同一文件）。

---

## 2. 启用方式

```
# 环境变量开关（experimental 功能默认关闭）
CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```

- **Windows 必须用 in-process 模式**：split-pane 显示不支持 Windows Terminal。teammate 全部跑在同进程内，通过消息交互，功能不减。
- 启用后先做一次 1 teammate 的冒烟验证（建团队→派 1 个小任务→hook 触发→标完成），通过再上量。冒烟失败 → 按 §0 退回 wave 模式并在 RUN-LOG 记录原因。

---

## 3. lead / teammate 分工

| 角色 | 职责 | 禁区 |
|---|---|---|
| **lead**（主会话） | 只做协调：建团队、拆派任务、按 constitution.md 审批 plan、汇总状态；上下文占用目标 ≤40% | ❌ 不亲自写代码；❌ 不把代码 diff 粘贴进主会话（用文件句柄传递） |
| **teammate**（3-5 个起步） | 每人**独占一片文件**（按模块边界划分），领 5-6 个任务；全新上下文只带 constitution + INDEX + 该任务 + 相关 steering + 相关 failed-attempts 条目 | ❌ 不碰别人的文件片区；❌ 未获 plan 批准不许写码 |

---

## 4. plan approval 流程

```
teammate 领到任务
   → 先进 plan mode，产出实施 plan
   → lead 对照 constitution.md + 相关 steering/ 文件审 plan
   → ✅ 批准 → teammate 获准写码
   → ❌ 拒绝 → 附具体理由打回，teammate 修订 plan 重提（不许绕过直接写）
```

这是 Karpathy「Think Before Coding」在多 agent 场景的机器化：**没有被批准的 plan，就没有写码权**。

---

## 5. 三 hook 与七条质量红线的映射表（exit 2 = 打回）

> ⚠️ **SSOT 约定**：红线判定标准的唯一权威是 `gan-engine/quality-redlines.md`，本表**不复述红线内容**，只写编号与检查载体。生成 hook 检查脚本时用动态注入占位符 `{{REDLINES_FULL_TEXT}}` 把 SSOT 全文塞入。

| Hook | 触发时机 | 机器强制内容 | exit 2 = |
|---|---|---|---|
| **TaskCompleted** | teammate 试图把任务标记完成时 | 代码级红线检查（R1 / R2 / R3 / R4 / R6，grep + 版本比对）+ 该任务对应 feature-ledger 条目确已验证通过 | **打回**：任务无法标记完成，违规位置回传给 teammate 修复后重试 |
| **TaskCreated** | 新任务被创建时 | 任务描述级红线检查（R5 OSS 扫描记录 / R7 环境断言证据）+ 与 beads 依赖图一致（不许凭空造无依赖关系的幽灵任务） | **拒绝创建**：理由回传，补齐证据后重建 |
| **TeammateIdle** | teammate 空闲时 | 查 `bd ready` 是否还有可开工任务；有则派发；无则检查是否 status lag 假卡死（见 §7） | **不许闲置**：注入下一个 ready 任务或触发卡死预案 |

**这就是"TaskCompleted hook exit code 2 = 七条红线的机器强制"**：v5 里红线靠 GAN reviewer 事后抓，Agent Teams 下不达标的任务在源头就标不了完成。

**每任务 GAN 审查保留**（superpowers v6 核验结论：每任务审查 + 末尾整分支深审**并存，不是二选一**）——hook 是机器 grep 级兜底，GAN reviewer 管语义级问题，两层不互相替代。

---

## 6. subagent 定义复用（限定生效范围）

复用 `.claude/agents/` 里已有的 subagent 定义给 teammate 时：

| 字段 | 是否生效 |
|---|---|
| `tools` | ✅ 生效 |
| `model` | ✅ 生效 |
| `skills` | ❌ **不生效** |
| `mcpServers` | ❌ **不生效** |

**实操含义**：teammate 需要某个 skill 的指令（如 GAN reviewer prompt）时，**把内容直接写进 teammate 的任务文本 / prompt**（走 file-based handoff 传文件句柄），不要指望 subagent 定义里的 `skills` 字段替你加载。

---

## 7. 已知限制与卡死预案

| 限制 | 影响 | 预案 |
|---|---|---|
| `/resume` 不恢复团队 | 会话中断 = 团队没了 | 状态全部外置（beads + feature-ledger），新会话重建团队后从 `bd ready` 无损续跑 |
| 一个会话只能有一个团队 | 不能双团队并跑 | 任务分批，跑完一批再换编制 |
| 团队不可嵌套 | teammate 不能再开子团队 | teammate 内部用普通 subagent 即可 |
| **task status 可能滞后（status lag）→ 下游任务依赖卡死** | 上游实际完成但状态没更新，`bd ready` 永远不放行下游 | **人工改状态兜底**：lead 核实上游确实完成（看 diff + feature-ledger）后手动更新任务状态 / `bd update`；同一依赖卡住 >30 分钟自动触发本预案；夜间模式下记入 autonomous-decisions.md |
| 整体 experimental（见 §0） | 任何环节可能坏 | 退回 wave 子 agent 模式 |

---

## 8. 成本模型

- **token 按 teammate 数线性增长**：n 个 teammate ≈ n 倍单会话实施成本（lead 协调开销另计，约 +20%）。
- **编制纪律：3-5 teammate 起步**。先 3 个跑一批验证"并行收益 > 协调开销"，确认后再加，上限以模块边界数为准（teammate 数 > 可独占文件片区数 = 必然踩脚）。
- 收益判断：任务间依赖越少、模块边界越清晰，并行越划算；强串行依赖链项目用 Agent Teams 是纯浪费，直接 wave 模式。

---

## 9. 降级路径（与 v5 一贯风格：降级而非失败）

| 情形 | 降级动作 | 损失 |
|---|---|---|
| env 未开 / 平台版本不支持 / PM 未点头 | 直接走 wave 子 agent 模式（`phases/07-implement.md`） | 无实时协作；红线机器强制退回由 GAN reviewer 承担 |
| 运行中损坏（工具被移除 / 团队状态异常） | 停团队 → `bd ready` 盘点剩余任务 → wave 模式续跑 | 同上，工件零损失 |
| hook 脚本自身出错误报 | 该 hook 临时降为 WARN（记录不阻塞），红线检查回归 GAN reviewer | 失去源头强制，保留事后抓 |

相关文件：`integrations/beads.md`（任务图操作）· `phases/07-implement.md`（wave 调度主流程）· `gan-engine/quality-redlines.md`（红线 SSOT）。
