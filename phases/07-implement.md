# ⌨️ 代码实施

> 内部编号：Phase 7
> 模式：🤖 Autonomous + /loop + 每 code task GAN
> 工作流：**wave 依赖调度**（按 beads 依赖图分 wave，wave 内并行、wave 间串行）+ 上下文预算纪律 + 可选 Agent Teams 执行后端（experimental）

## 目标
按 Phase 6 的任务账本（beads 任务图 + feature-ledger.json），以 **wave 依赖调度**开启多路并行实施。v6 相比 v5 的"前端/后端/DB 三路固定并行"，并行边界由**依赖图**决定而非工序组：`bd ready` 机器判定哪些任务可开工（无未完成 blocker），这批任务组成一个 wave——**wave 内并行、wave 间串行**。任务状态真相以 beads 为准。

## 输入
- **beads 任务图**（Phase 6 已 `bd create` 完毕；操作手册见 `integrations/beads.md`）
- `iteration-vault/feature-ledger.json`（AC 机器账本；本 phase 只许改 status 字段，且验证通过才许改 passing；标 passing **必须同条附可重放 `evidence`**——见 Step 4）
- `iteration-vault/06-task-breakdown.md`（人类可读快照，状态以 beads 为准）
- `iteration-vault/INDEX.md` + `iteration-vault/constitution.md` + `iteration-vault/steering/`（**每 task 子 agent 的唯一设计上下文**，不读全量设计文档）
- `iteration-vault/failed-attempts.md`（失败尝试共享记录，首次进入本 phase 时若不存在则创建空文件）
- `integrations/database-architect.md`（DB 任务用）
- `principles/karpathy-llm-coding.md`（**必读**：全局 LLM 编码 4 原则，spawn agent 时强制注入）
- `integrations/agent-teams.md`（仅当启用可选 Agent Teams 执行后端时）

## 工作流（5 步）

> **本 phase 是 Karpathy 4 原则最关键的应用点**。所有 spawn 的子 agent prompt 必须包含 4 原则的关键检查点。Read `principles/karpathy-llm-coding.md` 后再开干。

**Step 1：用 bd ready 划分 wave**

开工判定用机器命令，不用提示词约定：

```
Wave 循环:
  1. `bd ready` → 列出所有无未完成 blocker 的任务 = 当前 wave
  2. wave 内任务并行 spawn（见 Step 3）
  3. wave 内全部任务收尾（见 Step 4）后，回到 1 取下一个 wave
  4. `bd ready` 返回空 且 所有任务 closed → 进入 Step 5 合并
```

- ⚠️ `bd ready` 返回空但仍有 open 任务 = 依赖图有环或有任务卡死 → 主线程用 `bd show` 排查依赖，人工解环后继续
- 📉 **降级路径**：bd 不可用（未装 / `.beads` 损坏）→ 降级为按 `06-task-breakdown.md` 的依赖列手工做拓扑排序分 wave，照常跑 wave 调度，并在 implementation-log 记录降级原因

**Step 2：用 git worktree 隔离工作区**
触发 `superpowers:using-git-worktrees`，按以下规则建 worktree：
- 主 worktree：当前目录（用于做 schema 迁移、配置、不冲突的小改）
- wave 内并行任务若属于不同模块 / 可能碰同一片文件 → 每路一个独立 worktree（如 worktree-fe、worktree-be），互不阻塞

DB 任务通常在主 worktree 做（因为 migration 是单线串行的），由本 skill 主线程亲自做（而不是 spawn agent），因为 migration 涉及破坏性操作，需要 PM 主线确认每一步：
1. 写迁移脚本（向前 + 向后）
2. 在 dev DB 跑一次，验证 schema 正确
3. 检查现有数据兼容性
4. 准备回滚 SQL

（Read `integrations/database-architect.md` 作为提示。）

**Step 3：并行 spawn 实施 agent（上下文预算纪律）**
用 `subagent_type` = Agent 工具，触发 `superpowers:subagent-driven-development` + `superpowers:dispatching-parallel-agents`。

**上下文预算纪律**（学 GSD，硬性规则）：

| 规则 | 内容 |
|---|---|
| 主会话只协调 | 主会话目标占用 ≤40%，只做 wave 调度 / 冲突协调 / 账本更新，**不粘贴代码 diff 进主会话** |
| 子 agent 全新上下文 | 每 task 子 agent 用全新上下文，只带 4 样：`constitution.md` + `INDEX.md` + 该任务描述 + 相关 `steering/` 文件（按 steering 文件头的加载条件匹配） |
| 文件句柄传递 | diff 与任务文本用**文件路径引用**传递（学 superpowers v6 file-based handoffs）——prompt 里写"读 `iteration-vault/tasks/F1.md`"，不把内容粘贴进 prompt |
| 失败尝试注入 | 从 `failed-attempts.md` 摘出**与该任务相关**的条目注入 agent prompt，防止多 agent 重复踩坑 |

**每个 spawn 的 agent prompt 必含以下 Karpathy 4 原则检查点**（不可省略）：
```
执行任务前先输出：
1. 【Think Before Coding】我对本任务的核心假设（≤5 条）+ 任何模糊的地方
   → 如果假设关键且无法独立判断，停下来问主线程
2. 【Simplicity First】我会用什么模式实现？有没有用了"为将来扩展"的抽象？
   → 反过度工程：能 inline 就不抽函数，能 30 行就不写 200 行
3. 【Surgical Changes】我只改本任务必需的代码
   → 看到无关代码即使有问题也只记到 backlog，不顺手优化
4. 【Goal-Driven Execution】成功标准 = [PRD AC 编号 + 单测通过 + lint/type 0]
   → 循环迭代直到全部达成，不达成不 claim done
```

按任务类型的实施配方（wave 内按任务类型选，不再固定三路）：

**🚀 前端任务（独立 worktree）**：
- 用 `/autodev-iterate` 处理每个前端任务
- 适配重点：调用前注入项目实际 UI 风格 / 现有 design tokens（启动时检测）+ 任务 ID + 验收点
- 任务示例：
```
基于任务 F1（新增 XXX 页面，全文见 iteration-vault/tasks/F1.md），
请按 05-interface-design.md 的 UI 规格实施。
风格遵循项目现有 design tokens（启动时检测），所有新增组件先看是否能复用现有组件目录。
验收：UI 还原 90%+，dev server 跑起来 PM 能看到。
```

**🚀 后端任务（独立 worktree）**：
- 任务依赖 API：用 `/autodev-api` 先定契约，再 `/autodev-iterate` 实现
- 任务不依赖 API：直接 `/autodev-iterate`
- 适配重点：检查跨服务契约——若项目有自定协议/RPC 则遵循（参见项目定位文档，如有），否则用标准 REST/gRPC/事件

**🚀 数据库任务（主 worktree）**：见 Step 2，主线程亲自做。

**Step 4：每任务收尾（GAN + 双账本更新）**

每个任务完成后**立即**做，不许攒到 wave 结束：

1. **每任务 GAN 审查**（`integrations/gan-engine.md`）——保留不砍。事实注记：superpowers v6 核验结论是"每任务审查 + 末尾整分支深审（Phase 9）**并存**"，不是二选一
2. GAN + 单点验证通过 → 更新双账本：
   - beads：`bd close <task-id>`（或按需 update 状态）
   - `feature-ledger.json`：该任务对应的 AC 条目 status 改 `passing`——**验证通过才许改**，禁止提前宣布完工；只改 status 字段，禁删条目/改描述
   - 🔒 **可重放验收证据（强制）**：标 `passing` 时**必须同条附 `evidence` 字段**——填**通过的测试 id / 真实 API 响应快照路径 / Playwright 断言 id** 三者之一（可重放的客观证据，不是"GAN 说过了"这种自评口径）。**无证据不许自动标 passing**：该 AC 保持 `failing` 并在该条加 `note: "待早晨复盘抽查"`，降级为早晨复盘人工抽查项。**弱化"同源 GAN 自己判自己过就改账本"的四合一闭环**——账本变绿以可重放证据为准，不以同源 AI 自审为准。
     ```json
     { "id": "AC-1", "desc": "...", "status": "passing", "evidence": "test:submit_form_success#L42" }
     ```
3. 失败 → 向 `failed-attempts.md` **追加一条**（格式见下），beads 该任务保持 open / 标 blocked，留给主线程处理

**`failed-attempts.md` 格式**（vault 根，只追加不删改）：
```markdown
## [YYYY-MM-DD HH:mm] 任务 <ID>：<一句话方案描述>
- 做了什么：<尝试的方案 / 改了哪些文件>
- 为什么不行：<失败根因，如"库 X 的 API 在 v3 已废弃"/"该路径有隐藏的循环依赖">
```

**Step 5：wave 间同步 + 合并回主分支**

每个 wave 收尾时，主线程做一次同步：
- 检查各路进度（agent 跑得怎么样、beads 状态是否都已更新）
- 检查接口契约是否一致（前端在调的接口、后端真的实现了吗）
- 检查冲突点（多路在改同一文件吗）→ 发现冲突：暂停涉及的路，主线程协调后再继续

所有 wave 完成后，触发 `superpowers:finishing-a-development-branch`：
- 把各 worktree 的改动 merge 回主
- 处理 merge 冲突（手动 / 由本 skill 协调）
- 主 worktree 上做最后的"全栈联调"快速跑通

## 🧪 可选执行后端：Agent Teams（experimental）

> ⚠️ **experimental 声明**：Agent Teams 是 Claude Code 实验特性，历史上有过破坏性变更（v2.1.178 曾移除 TeamCreate/TeamDelete，team_name 字段已 deprecated）。**绑定要浅**——坏了随时退回本 phase 默认的 wave 子 agent 模式，不影响流水线其余部分。

**启用条件**（二选一，否则一律用默认 wave 子 agent 模式）：
- PM 显式要求用 Agent Teams
- 任务数 ≥15 **且**模块边界清晰（每 teammate 能独占一片文件）

**规格速查**（完整试点手册见 `integrations/agent-teams.md`）：

| 项 | 规格 |
|---|---|
| 启用方式 | env `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` |
| Windows | 用 **in-process 模式**（split-pane 不支持 Windows Terminal） |
| 团队规模 | 3-5 teammate，每人**独占一片文件**，各领 5-6 个任务 |
| 写权限流程 | teammate 先进 plan mode，lead 按 `constitution.md` 批准后才准写 |
| 质量门禁 | **TaskCompleted hook exit code 2 = 七条质量红线（R1-R7）的机器强制**——不达标的任务无法标记完成，这是 hook 级硬关卡而非提示词约定 |
| 已知坑 | task status 可能滞后导致依赖卡死 → 人工改任务状态兜底 |
| 成本 | token 按 teammate 数**线性增长**，3-5 人起步别贪多 |

**不因 Agent Teams 省略任何质量环节**：每任务 GAN 审查照常保留（与 Phase 9 末尾整分支深审并存）；双账本更新（beads + feature-ledger）照常执行。

📉 **降级路径**：Agent Teams 出现不可恢复问题（status 卡死无法人工解、行为异常）→ 停用，退回 wave 子 agent 模式接着跑，已完成任务状态以 beads 为准不丢失。

## 产出

**文件**：`iteration-vault/07-implementation-log.md`

结构：
```markdown
# 实施日志: <feature-name>

## Wave 调度
| Wave | 任务 | 并行度 | 状态 |
|---|---|---|---|
| 1 | D1, B1 | 2 | ✅ |
| 2 | B2, F1 | 2 | ✅ |
| 3 | F2, T1 | 2 | ✅ |

## 执行后端
- [默认 wave 子 agent 模式 / Agent Teams（N teammate）]

## Worktree 布局
- main: <commit hash>
- fe: <branch> @ <commit>
- be: <branch> @ <commit>

## 任务完成情况（快照，状态真相以 beads 为准）
| 任务 ID | 状态 | 实际工时 | 备注 |
|---|---|---|---|
| F1 | ✅ | 2h | - |
| F2 | ✅ | 1h | - |
| B1 | ✅ | 3h | 改了原计划的 X 字段 |
| D1 | ✅ | 1h | 迁移脚本通过 |

## 双账本同步
- beads：[N] closed / [M] blocked（应为 0）
- feature-ledger.json：[X]/[Y] passing

## 冲突 & 调整记录
- [时间] [冲突点] [解决方式]
- 失败尝试详见 failed-attempts.md（本次新增 [K] 条）

## 联调结果
- 前后端契约：✅ 通过
- DB schema：✅ 应用启动正常
- 已知遗留：[1-2 个发现但本 sprint 不处理的小问题]

## 提交记录
- fe: [commits]
- be: [commits]
- db: [migration files]
```

**对 PM 的摘要**：
```
实施完成。wave 调度情况：
- 共 [W] 个 wave、[N] 个任务全部 ✅（beads 无悬挂任务，feature-ledger [X]/[X] passing）
- 前端 [N] 个 / 后端 [N] 个 / 数据库迁移 [N] 个（可回滚）
- 失败尝试记录 [K] 条（详见 failed-attempts.md，已供后续 agent 避坑）
全栈联调通过。已经合并回主分支。
进入代码债扫描阶段。
```

## 关卡处理
本阶段**不是** ⛳ 关卡。但若实施过程中发现架构设计与实际不符（如 API 设计在前端调用时不顺手），暂停当前 wave，回到 Phase 4 调整。

## 失败回退
- 某任务 agent 卡住 / 跑出错误代码 → 主线程接手，单步排查（用 systematic-debugging），失败方案记入 failed-attempts.md
- `bd ready` 返回空但仍有 open 任务（依赖环 / 状态卡死）→ 主线程 `bd show` 排查，人工改状态兜底
- bd 不可用（未装 / `.beads` 损坏）→ 降级为 06-task-breakdown.md 手工拓扑排序分 wave，记录降级原因
- Agent Teams 不可恢复异常 → 退回 wave 子 agent 模式（见上节降级路径）
- 多路冲突严重（合并不动） → 放弃 worktree，回退到串行模式，按 wave 顺序逐个做
- DB 迁移在 dev 库失败 → 暂停所有路，先解决 DB，再续

## 🤖 过夜跑模式（v2 标准做法，不再是可选）

**v2 默认就是过夜跑场景**——PM 已在 PRD 关卡 ✅ 通过，离场了。本 phase 配合 autonomous 全链路用 `/loop` 跑完。

### 启动 /loop 的标准命令

按任务量决定循环间隔：

| 任务数 | 循环命令 | 总时间预期 |
|---|---|---|
| ≤ 5 | `/loop 15m /autodev-iterate <next-task>` | 1-2h |
| 6-15 | `/loop 30m /autodev-iterate <next-task>` | 3-6h |
| 16-30 | `/loop 45m /autodev-iterate <next-task>` | 8-15h（过夜级） |
| > 30 | **触发"建议拆 sprint" 决策**，不直接跑 | 应该 R0：在 Phase 6 标 ⚠️ |

### 每轮 loop 内部做什么

```
Loop tick:
  1. `bd ready` 取当前可开工任务（降级：06-task-breakdown.md 找无未完成依赖的任务）
  2. spawn 子 agent 实施该任务（全新上下文：constitution + INDEX + 任务 + 相关 steering
     + failed-attempts 相关条目；含 Karpathy 4 原则注入）
  3. 实施完成后自动调 verification-loop 单点验证 + 每任务 GAN
  4. 通过 → bd close + feature-ledger 对应 AC 改 passing（**必须同条附可重放 evidence：测试 id / API 快照路径 / Playwright 断言 id；无证据不许自动标 passing，该 AC 留 failing + note 待早晨复盘抽查**），更新 implementation-log
     失败 → failed-attempts.md 追加一条 + beads 标 blocked，留给主线程后续处理（不阻塞 loop）
  5. 写一行进度到 autonomous-decisions.md
  6. 进入下一 tick
```

### loop 终止条件

| 触发 | 行为 |
|---|---|
| `bd ready` 返回空且所有任务 closed（feature-ledger 无 failing）| loop 自动停 → 进入 Phase 8 |
| 同一任务连续失败 3 次 | loop 暂停 → 写 ESCALATION-R3 → 等 PM |
| 触发 R4（要删既有功能）| loop 暂停 → 写 ESCALATION-R4 → 等 PM |
| `bd ready` 返回空但仍有 open 任务（依赖卡死）| loop 暂停 → 写 INFRASTRUCTURE_ERROR.md → 等 PM |
| 单 tick 超过 60 min 无进展 | loop 暂停 → 写 INFRASTRUCTURE_ERROR.md → 等 PM |
| PM 显式说"停止" | 立即停 |

### 早上 PM 回来看什么

- `iteration-vault/07-implementation-log.md` 总览所有任务状态（wave 表 + 双账本同步段）
- `iteration-vault/feature-ledger.json` 看 AC 还有几个 failing
- `iteration-vault/failed-attempts.md` 看夜里踩过什么坑
- `iteration-vault/autonomous-decisions.md` 看 loop 里每个 tick 做了什么
- 如有 escalation：`ESCALATION-R*.md` 必看

### 与 continuous-agent-loop / verification-loop 的关系

- `/loop` 是入口
- 内部决策"是否继续 / 怎么继续"由 `continuous-agent-loop` 提供
- 每轮验证由 `verification-loop` 接管

本 phase 是这三者组合用的标准案例。
