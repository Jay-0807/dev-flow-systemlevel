# 📐 影响面分析

> 内部编号：Phase 3
> 模式：🤖 Autonomous（代码库现状勘察 + 影响面分析 + ADR 记录）

## 目标
让 Claude 在动手前先**摸清楚**：当前代码库里哪些模块会被本次需求影响，哪些接口要改，哪些数据表要动，会不会触发回归风险。给架构师视角的依据。

## 输入
- `iteration-vault/02-PRD.md`（确认通过的 PRD）
- 当前工作目录的代码库（默认工作目录根）
- `templates/impact-analysis.md`

## 工作流（4 步）

### 🚀 CodeGraph 加速层（条件式 · 贯穿 Step 1 + Step 2，2026-05-30 加）

**前置检测**：用 Glob 查 `<项目根>/.codegraph/codegraph.db` 是否存在。
- 存在 → 该项目已建 CodeGraph 索引。Step 1 摸底**优先**用 `codegraph_context` 喂给 onboarding agent（或主线程直接拿影响面）、Step 2 交叉验证用 `codegraph_callers` 替代 Grep 查 import（token/tool-call 大降）。
- 不存在 → 跳过本层，Step 1/2 照原逻辑（onboarding agent + Grep）。若项目是 TS/JS/Py/Go 等 CodeGraph 支持的栈且文件 >50，在 autonomous-decisions.md 建议「下次跑前 `codegraph init -i` 可省 token」。

**可用时调用**（传 `projectPath=<项目根>`）：
- `codegraph_context(task=<英文需求短语>)` — 一次拿入口点 + 相关符号 + 码
- `codegraph_impact(symbol=<英文符号>,depth=2)` — 改动影响面
- `codegraph_callers/callees(symbol=<英文符号>)` — 精确调用链（替代 Step 2 Grep）

**2 条铁律**：① 英文 query（中文几乎空响应）；② 查函数/类/方法最准，常量/schema 字段追不到调用方 → 改查承载它的函数名。
**边界**：CodeGraph 只索引代码不含 .md → 设计文档/README/schema 注释仍用 Read/Grep。

### 🎯 Serena 符号精确层（条件式 · 🆕 v6，可选）

**前置检测**：检查 Serena MCP 是否已配置（工具列表里有 `mcp__serena__*`，如 `find_referencing_symbols`）。**未配置 → 跳过本层**，Step 1/2 照 CodeGraph + Grep 逻辑走，不受任何影响（Serena 是可选增强，非依赖）。

**与 CodeGraph 的分工**（互补，不是二选一）：

| 工具 | 管什么 | 强项 | 已知短板 |
|---|---|---|---|
| CodeGraph | 图谱 / 影响面 | `context` / `impact` / `trace` 一次拿宏观全貌，token 省 | 中文 query 空响应；常量/schema 字段追不到调用方 |
| Serena | 精确符号 | LSP 编译器级 `find_referencing_symbols`，逐符号 100% 精确引用清单 | 一次一个符号，不出宏观图谱 |

**可用时怎么用**：
- **补 CodeGraph 盲区**：常量 / schema 字段 / 枚举值这类 CodeGraph 追不到调用方的符号 → 直接 `find_referencing_symbols` 查精确引用。
- **Step 2 交叉验证升级**：对 top 5 关键文件里的核心符号，用 `find_referencing_symbols` 替代 Grep 抽样（编译器级判定，比字符串匹配假阳/假阴都低）。
- **重命名 / 签名变更类改动**：影响面清单必须逐符号过一遍 Serena，防止 Grep 漏掉的动态引用。

**Step 1：调 engineering-codebase-onboarding-engineer 摸底**
用 Agent 工具：`subagent_type: "engineering-codebase-onboarding-engineer"`，喂给它的 prompt：

```
任务：基于以下 PRD，扫描当前代码库，识别出会被本次需求影响的所有模块、接口、数据表、配置项。
PRD 内容：[贴 02-PRD.md 全文或核心段]
输出：
1. 直接影响模块清单（路径 + 文件 + 函数级）
2. 间接依赖模块（通过 import / API 调用 / 共享状态）
3. 涉及数据表 / Schema 变更
4. 涉及环境变量 / 配置文件
5. 共享的工具函数 / utils
6. 可能的回归风险点（哪些既有功能会因为本次改动可能挂掉）
请按 templates/impact-analysis.md 的格式输出。
```

**Step 2：交叉验证（用 Grep + Glob 抽样核实）**
agent 给出的影响面列表可能漏或假。本 skill 在主线程做抽样验证：
- 对 agent 列出的 top 5 关键文件，用 Grep 查它们被 import 的位置
- 对涉及的 API 路径，用 Grep 查它们在前后端的所有引用点
- 对数据表，看是否有迁移文件需要同步

发现遗漏 → 追加到清单，标"主线程补"。

**Step 3：风险分级**
对每个影响点打标签：
- 🟢 **低风险**：纯加法（新增独立文件/路由），不动既有逻辑
- 🟡 **中风险**：扩展既有接口/字段，需要兼容旧调用
- 🔴 **高风险**：修改既有逻辑/破坏性 schema 变更，需要数据迁移 + 全量回归

**Step 4：ADR 记录 + 门禁规则标注（🆕 v6 后半步）**
影响面与风险清楚后，对本次迭代的"非显然"架构决策调 `adr-skill` 记录到 `iteration-vault/03-adr.md`（MADR 格式，与 Phase 2.5 收敛方案衔接）。

**🆕 v6 新增一步**：ADR 写完后逐条检查，凡**可翻译为 dependency-cruiser 规则**的决策（即能表达成「从 X 层/目录 到 Y 层/目录 的依赖 允许/禁止」的模块边界类决策），在该条 ADR 末尾加一行标注：

```markdown
> 🚦 可翻译为 dependency-cruiser 规则：forbidden — from: src/ui/** to: src/data/**
```

- **用途**：Phase 10 六层验收的 **L3.5 确定性架构门禁**按这些标注生成 `.dependency-cruiser.cjs`，把口头架构约定变成机器可判的硬门禁（翻译对照表与规则模板见 `integrations/dependency-cruiser.md`）
- **非 JS/TS 项目** → 标注照写（决策本身仍有效、留作文档约束），L3.5 执行时降级为"跳过并记录"
- **本迭代无可翻译决策** → 在 03-adr.md 末尾写一行「本迭代无可门禁化决策」，防止 Phase 10 误判为遗漏

**🆕 v6 门禁自检（两道轻校验，ADR 目前无对抗审无门禁，这里补最低限度）**：

① **确定性校验 — 门禁规则可解析性自检**：对每条上面写出的 `🚦 可翻译为 dependency-cruiser 规则` 标注，机器自检其 `forbidden/allowed — from: … to: …` 语法能被 dependency-cruiser 解析（字段齐全、glob 合法、from/to 非空）。这是确定性判定，不跑 GAN。
- 解析失败 → 就地修标注（最多重试 2 次）；仍失败 → autonomous-decisions.md 留痕，标注降级为纯文档约束，Phase 10 L3.5 跳过该条并记录。
- dependency-cruiser 未装 → 仅做字段/glob 静态自检，能装后 L3.5 会正式跑一遍（呼应降级路径纪律）。

② **非显然架构决策轻 GAN（省 token，只审非显然决策）**：对本迭代 ADR 逐条判"显然/非显然"——
- **显然决策**（业界唯一合理解、纯遵循项目既有约定、无候选可对比）→ **不跑 GAN**，直接落 03-adr.md。
- **非显然决策**（有 2+ 合理候选、引入新库/服务、改既有模块边界、涉及可逆性存疑的取舍）→ 调 GAN 引擎跑**一轮**轻审（`task_type: architecture`，N=1 单轮，输出 `iteration-vault/03-adr-gan/`），只审"这个决策的依据是否站得住、有无更简候选被忽略"。
  - pass → 落 03-adr.md。
  - needs_improvement → 标记 + 留 Phase 4 §1 大架构 GAN 兜底，仍落 03-adr.md（不阻塞）。
  - GAN 不可用 → 降级单 gen + Karpathy 自检，留痕降级。

## 产出

**文件**：`iteration-vault/03-impact-analysis.md`（用 templates/impact-analysis.md）+ `iteration-vault/03-adr.md`（含 🚦 门禁标注 + 已过门禁自检）+（有非显然决策时）`iteration-vault/03-adr-gan/`（轻 GAN trace）

核心内容：
```markdown
# 影响面分析: <feature-name>

## 直接影响（agent 识别 + 主线程核实）
| 文件路径 | 函数/区块 | 影响类型 | 风险等级 |
|---|---|---|---|

## 间接依赖
...

## 数据库变更
- 新增表 / 字段：
- 修改字段：
- 迁移脚本是否需要：

## 配置 & 环境变量
- 新增：
- 修改：

## 回归风险
- 高风险点 1：<描述> + 建议覆盖测试

## 实施顺序建议
- 先动 [X]，再动 [Y]，最后动 [Z]，原因：依赖关系
```

**对 PM 的摘要**（口头）：
```
影响面分析完成。本次改动：
- 涉及 [N] 个文件、[M] 个接口、[K] 个数据表
- 风险分级：🔴 高风险 [N1] 个、🟡 中风险 [N2] 个
- 主要回归风险：[1-2 个最值得 PM 知道的]
现进入架构设计阶段。
```

## 关卡处理
本阶段**不是**⛳关卡。但若发现严重风险（如 PRD 里写的功能与现有架构根本冲突），暂停并升级到"PRD 需要重做"，回到 Phase 2。

## 失败回退
- agent 无法理解代码库（无现有设计文档或代码非常陈旧）→ 提示 PM 先跑一次 `/autodev-reverse` 反向生成文档
- 影响面过大（> 50 个文件）→ 建议把本次需求拆成 2-3 个小迭代
