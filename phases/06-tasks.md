# 📋 任务拆解

> 内部编号：Phase 6
> 模式：🤖 Autonomous + GAN（任务分解 & sprint 排期）
> v4 含自动估算工时：< 8h 单批跑 / ≥ 8h 主动提示是否分批
> v6 新增双写机器账本：beads 持久任务图 + feature-ledger.json 契约账本
> ⚠️ **v6 GAN 收窄**：本 phase GAN 只审**工程判断**（拆解粒度是否合理 / 兜底任务是否完整）。「AC 全覆盖 / 无幽灵任务 / 依赖无环」这三个覆盖维度**由 Phase 6.5 覆盖矩阵确定性判定**，GAN 不再重复概率审——避免 GAN 概率审一遍、6.5 又确定性跑一遍。

## 目标
把 PRD + 架构 + UI（如有）转化为**可被一个一个 check 掉的任务树**，标注依赖关系、工时预估、责任分组（前端/后端/DB/测试）。本 phase 是 **Autonomous 自治 + 异常标记**（不是 PM 关卡）：任务数/工时属工程判断，PM 判不了、不塞；真正该 PM 拍板的**任务范围/优先级/deadline**并入早晨复盘一条呈现（见下 Autonomous 决策段）。

v6 起，markdown 任务树不再是唯一载体：任务树同步写入 **beads**（跨会话依赖图，`bd ready` 可机器判定谁能开工），验收标准同步写入 **feature-ledger.json**（防"提前宣布完工"的契约账本）。

## 输入
- `iteration-vault/02-PRD.md`
- `iteration-vault/04-architecture-and-api.md`
- `iteration-vault/05-interface-design.md`（如有）
- `templates/task-breakdown.md`
- `integrations/beads.md`（beads 操作手册，Step 5 用）

## 工作流（5 步）

**Step 1：调 superpowers:writing-plans 起任务树骨架**
触发：自动 invoke writing-plans。
喂给它：PRD 核心段 + 架构方案。
要求它**只列任务**，不重复架构内容：

```
基于附加的 PRD 和架构，输出一个分层任务树：
- 顶层按"工序组"分（前端 / 后端 / 数据库 / 测试 / 部署）
- 每个工序组下列具体任务
- 每个任务标依赖关系（依赖哪些前置任务完成）
- 不要重复架构内容
```

**Step 2：调 product-sprint-prioritizer 评估工时 + 排期**
用 Agent 工具调 `product-sprint-prioritizer`，输入任务清单：

```
请为以下任务列表评估：
1. 每个任务的相对工时（小 / 中 / 大）
2. 推荐执行顺序（关键路径优先）
3. 哪些任务可以并行（不同工程师同时做）
4. 是否需要拆得更细（避免单任务 > 1 天）
5. 整体 sprint 周期建议（1 周 / 2 周 / 3+周）
```

**Step 3：识别并行机会**
本 skill 主线程审查任务树，标注：
- 🚀 **并行组 A（前端）**：所有不依赖后端接口完成的前端任务
- 🚀 **并行组 B（后端）**：所有不依赖前端确定的后端任务
- 🚀 **并行组 C（DB）**：数据迁移、schema 变更
- 🚦 **串行关键路径**：必须按顺序做的、不能并行的任务

这个标注会指导 Phase 7 怎么 spawn 并行 agent。

**Step 4：风险 & 兜底任务补全**
检查任务树是否包含：
- ✅ 测试任务（单元 / 集成 / e2e 至少各 1 条）
- ✅ 文档任务（API doc、README 更新、release notes 草稿）
- ✅ 监控任务（日志埋点 / 告警规则配置）
- ✅ 灰度任务（feature flag / 灰度配置）
- ✅ 回滚任务（数据迁移逆向 / feature flag 关闭）

缺哪个补哪个。

**Step 5：双写机器账本（beads + feature-ledger.json）** 🆕 v6

markdown 任务树定稿后，同步写入两个机器可读账本。**此后任务状态以 beads 为准，markdown 只是当时的快照**（Phase 7 开工判定、Phase 12.5 复盘都查 beads，不查 markdown）。

**5a. beads 持久任务图**

1. 检查项目是否已初始化：项目根不存在 `.beads/` → 先跑 `bd init`
2. 逐任务 `bd create`，带上任务树里标注的依赖关系：
   - 任务间依赖 → `blocks` 类型（B2 依赖 B1 完成 = B1 blocks B2）
   - 工序组/epic 与子任务 → `parent-child` 层级 ID
3. 写完后用 `bd ready` 自检：输出的"无 blocker 可开工任务"应与 Step 3 标注的并行组 A/B/C 首批任务一致，不一致 → 回查依赖录入是否漏了

详细命令与运维警示（锁版本 / 单写者）见 `integrations/beads.md`。

**5b. feature-ledger.json 契约账本**

从 PRD 的验收标准（acceptance criteria）逐条生成，落在 **vault 根**（`iteration-vault/feature-ledger.json`）：

```json
{
  "feature": "<feature-name>",
  "created": "<日期>",
  "acceptance_criteria": [
    { "id": "AC-1", "desc": "用户提交表单后 2 秒内看到成功提示", "status": "failing" },
    { "id": "AC-2", "desc": "重复提交被拦截并提示", "status": "failing" }
  ]
}
```

**铁律（写进账本文件头注释也要写进后续 phase 的 agent prompt）**：
- 初始所有条目 `status: "failing"`——还没写代码，当然全 failing
- **此后所有 phase 只允许改 `status` 字段**（`failing` → `passing`，且必须验证通过才许改）
- **禁止删条目、禁止改 `desc` 描述**——这是防"提前宣布完工"的核心机制：agent 不能通过删掉难做的 AC 或改写描述来"达标"，Phase 10 的 L1 契约验收以本账本全绿为通过前提

**⚠️ 降级路径（beads 未装 / `bd` 命令不可用）**：
跳过 5a，退回纯 markdown 模式——任务状态以 `06-task-breakdown.md` 里的 checkbox 为准（v5 老办法），并在 `autonomous-decisions.md` 记一条 ⚠️「beads 不可用，本次迭代任务图退回 markdown，Phase 7 开工判定改为人工按依赖列排序」。**feature-ledger.json 不降级**——它只是一个 JSON 文件，不依赖任何外部工具，必须照写。

## 产出

**文件**：`iteration-vault/06-task-breakdown.md`（用 templates/task-breakdown.md）

结构：
```markdown
# 任务分解: <feature-name>

## Sprint 概览
- 预计周期：[N] 天
- 关键路径：[Task A → Task B → Task C]
- 并行机会：[3] 组

## 任务树

### 工序组：前端
| ID | 任务 | 工时 | 依赖 | 并行组 | 验收点 |
|---|---|---|---|---|---|
| F1 | 新增 XXX 页面 | M | - | A | UI 还原 90%+ |
| F2 | 接入新接口 | S | B2 | - | 数据加载成功 |

### 工序组：后端
| ID | 任务 | 工时 | 依赖 | 并行组 | 验收点 |
|---|---|---|---|---|---|
| B1 | 新增 API /xxx | M | D1 | B | 通过单元测试 |

### 工序组：数据库
...

### 工序组：测试
...

### 工序组：部署 & 运维
...

## 关键路径甘特图（文字版）
Day 1: D1, B1 // 数据库 + 后端基础
Day 2: B2, F1 // 后端核心 + 前端骨架（并行）
Day 3: F2, T1 // 前端接入 + 测试
Day 4: 部署 + 验收
```

**机器账本（v6 双写，Step 5 产出）**：
| 账本 | 位置 | 作用 | 真相源地位 |
|---|---|---|---|
| beads 任务图 | 项目根 `.beads/` | 任务状态 + 依赖图，`bd ready` 判定谁能开工 | 任务状态以它为准，markdown 只是快照 |
| feature-ledger.json | `iteration-vault/feature-ledger.json` | 每条 AC 一项，初始全 failing | Phase 10 L1 契约验收以它全绿为通过前提 |

**对 PM 的摘要**：
```
任务分解完成（路径：iteration-vault/06-task-breakdown.md）。
关键数字：
- 共 [N] 个任务，预计 [M] 天 sprint
- 并行机会：[3] 组（前端/后端/DB 大段并行）
- 关键路径：[最关键的 3 个任务]
- 已包含测试 [N] 条、监控埋点 [M] 个、灰度方案
- 验收账本：[K] 条验收标准已记入 feature-ledger.json，全部待达成，做完一条点亮一条
请关注：[1-2 个 PM 需要决定的事，如 deadline 是否合理]
```

## 🤖 Autonomous 决策（v2）

**不再调 AskUserQuestion**（本 phase 不是 PM 关卡）。完成任务分解后直接进入 Phase 7，但需：

> 📌 **任务范围/优先级进早晨复盘**：deadline 合理性、优先级取舍属**业务判断**，PM 该拍板——不在此处同步阻塞，而是并入**早晨复盘一条**（异步、沉默即继续）。任务数/工时是工程判断，PM 判不了，不塞进复盘。

### 1. autonomous 决策记录

把任务分解的关键决策记入 `iteration-vault/autonomous-decisions.md`，典型 2-5 条：
- 任务粒度（是否进一步拆 XL 任务）
- 并行度（前后端是否同步起）
- 测试占比（是否给关键路径加额外测试）
- sprint 周期估计

### 2. 自检（无 escalation 触发条件）

本 phase 不触发任何红线（红线在 phase 4/7/9/10）。但要做以下自检：

- [ ] 总工时 vs PRD 暗示的 deadline 是否合理？严重不合理（如 PRD 暗示 1 周但任务量需要 1 月）→ 在 autonomous-decisions.md 标 ⚠️ 让 PM 早上注意
- [ ] 任务数是否过多？> 30 个 → 触发"建议拆分"决策（不是 escalation，但记到 ⚠️）
- [ ] 关键路径是否过长？> 5 天 → 同上标 ⚠️
- [ ] 是否包含测试 / 监控 / 灰度任务？缺哪个补哪个（按 Karpathy Goal-Driven 强制要求验收点）
- [ ] 双写账本是否落位？beads 任务数 = markdown 任务数（或已记录降级 ⚠️）；feature-ledger.json 条目数 = PRD 验收标准数，且全部 `failing`

自检通过 → autonomous 进入 Phase 7。

## 失败回退
- 任务数 > 30 个 → 建议拆成多个 sprint，把本次 sprint 范围缩小
- 关键路径过长（> 5 天串行）→ 重新审视架构，看能否更多并行
