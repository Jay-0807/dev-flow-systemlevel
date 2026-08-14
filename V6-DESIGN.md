# V6 设计文档（施工图 + 永久变更记录）

> **日期**：2026-07-05。**定位**：v6 = v5 + 系统级基础设施层，面向"系统级/多模块/跨周期"大型项目的试测版。v5 原版继续服务日常中小需求，两者并存、互不调用。
> **证据来源**：2026-07-05 对开源 AI 编码生态的 24-agent 调研+核验（4 研究员 + 20 怀疑论核验员逐项抓 GitHub/官方文档），结论沉淀于 `~/.claude/projects/D--cursor-project/memory/reference_ai_coding_oss_2026_07.md`。

## 核心判断（为什么有 v6）

v5 在**流程编排**维度（17 阶段/GAN 对抗审查/风险分级/夜间自治）已超过 2026 开源前沿——全生态无对应物，不需要向任何框架看齐。真缺口在 4 个 **基础设施原语**（prompt 写不出来的东西）：

| 缺口 | 采用方案 | 版本（2026-07-05 核验） |
|---|---|---|
| 持久规格库（"系统现在是什么行为"的真相源） | OpenSpec（Fission-AI，MIT） | CLI 1.5.0 已全局安装 |
| 持久任务图（跨会话依赖图 + ready-work 机器判定） | beads（gastownhall/beads，MIT，Windows 原生） | bd 1.1.0 已全局安装 |
| 符号级精确工具（LSP 引用查找 + 符号级编辑） | Serena MCP（oraios，MIT）——**可选，未装**，装了才启用 | v1.5.3 |
| 确定性架构门禁（模块边界硬约束） | dependency-cruiser（MIT，需 Node 22+） | v18，按项目 devDependency 安装 |

外加平台原生执行层（可选试点）：Claude Code Agent Teams（**experimental**）、security-guidance 插件（已装）、superpowers v6.1.1（已重装为插件版）。

## 两条已拍板的哲学声明（PM 2026-07-05 批准，须写进 SKILL.md 显式声明）

1. **规格真相源双轨制**：`iteration-vault/` 继续记**流程史**（每次迭代怎么做的，按迭代组织）；`openspec/specs/` 是**系统当前行为**的真相源（按域组织，随每次变更合并更新）。两者分工，不互相替代。
2. **v6 定位收缩试验**：执行层优先用平台原生原语（Agent Teams hook 硬关卡等），v6 skill 本体收缩为"PM 治理层"（关卡 + 文档体系 + 风险策略 + 经验召回）。v5 不动，效果在 v6 试出来再说。

## 触发隔离（关键！防止与 v5 抢触发）

v6 **仅在下列情况触发**：用户明确说「用 v6」「v6 跑」「系统级项目」「大项目流水线」，或工作目录已存在 `openspec/` 目录（说明该项目已是 v6 管辖）。其余一切需求默认走 v5。SKILL.md 的 description 必须写清这条规则 + 写明"日常中小需求请用 dev-flow-standard（v5）"。

## 变更清单（按文件）

### C1. SKILL.md（重写关键段）
- frontmatter `name: dev-flow-systemlevel`；description 按"触发隔离"重写，开头标注【系统级试测版 v6】。
- 新增「v6 vs v5」对照小节 + 上述两条哲学声明。
- 8 大模块 → 12 模块：+模块 9 规格真相源（OpenSpec 双轨）/ +模块 10 持久任务图（beads + feature-ledger）/ +模块 11 确定性门禁（dependency-cruiser L3.5）/ +模块 12 平台原生执行层（Agent Teams 试点 + security-guidance）。
- 工作流 ASCII 图与 phase 表：Phase 6 后插入 **Phase 6.5 工件互查门禁 ⛔**；Phase 7 标注 wave 调度；Phase 10 标注六层验收；Phase 11.5 标注双向漂移。
- 「与本机其他资源的协作」加：OpenSpec CLI / beads / Serena（可选）/ dependency-cruiser / security-guidance 插件 / superpowers v6（插件版，file-based handoff 风格）。
- 反方观点小节更新：Agent Teams experimental 风险（v2.1.178 曾有破坏性变更）、beads schema 迁移需锁版本、token 成本按 teammate 线性。

### C2. phases/05.9-compress.md（压缩 → 治理工件化）
- 产出从 INDEX.md + RULES.md 改为：**INDEX.md + constitution.md + steering/**。
  - `constitution.md`（<60 行，版本化治理文件，学 spec-kit .specify/memory/constitution.md）：Karpathy 5 条 + 项目铁律 + 架构不变量；每次迭代可修订，文件头记版本号与修订原因；后续所有 phase 的 agent prompt 必须引用它。
  - `steering/` 分域文件（学 Kiro：内置 3 类 product.md / tech.md / structure.md；命中风险面时追加 security.md / testing.md）：每文件 <40 行，标注加载条件（always / 按文件路径匹配）。
- INDEX 生成新规则（学 aider repomap）：按**引用热度排序**（CodeGraph 可查 callers 数时用它，否则用 grep 计数近似）+ **固定 token 预算**（INDEX 总量 ≤100 行不变，超预算砍排名靠后的）。
- 大仓库配方（学 CodeWiki，86K+ LOC 实证）：仓库装不进上下文时→依赖感知切分模块→每模块一个子 agent 压缩→自底向上合成总 INDEX。
- 多模块项目：每模块目录产出**路径作用域**的嵌套 `CLAUDE.md`（注意：Claude Code **不读 AGENTS.md**，官方文档明示，载体必须是嵌套 CLAUDE.md / .claude/rules path 前缀）。
- 同步新建 templates/constitution-template.md + templates/steering-templates.md（三合一示例）。

### C3. 新建 phases/06.5-artifact-analyze.md + 更新 phases/MANIFEST.md
- **Phase 6.5 工件互查门禁**（学 spec-kit /speckit.analyze，时序=tasks 之后、implement 之前）：把 02-PRD / 04-architecture-and-api / 05-interface-design / 06-task-breakdown 四份工件互查——矛盾（PRD 说 A 架构说 B）、覆盖缺口（PRD 的 AC 没有对应任务）、幽灵任务（任务不对应任何 AC）。产出 `06.5-analyze-report.md`（INFO/WARN/ERROR 三级）；**ERROR 阻塞 Phase 7**，回退到出问题的工件 phase 修复后重跑。夜间模式下 ERROR 触发 escalation。
- MANIFEST.md：18 步骤表（加 6.5，业务名「🔎 设计一致性核对」），并把 Phase 10 业务名后注明「六层验收」。

### C4. phases/06-tasks.md（任务拆解 → 双写机器账本）
- 保留 markdown 拆解，新增**双写**：
  - **beads**：项目未初始化则 `bd init`；每任务 `bd create` 带依赖关系（blocks/parent-child），epic 用层级 ID。此后任务状态以 beads 为准，markdown 只是快照。
  - **feature-ledger.json**（学 Anthropic 长跑 harness 篇）：每条 AC 一项 `{id, desc, status: "failing"}`，初始全 failing；**此后所有 phase 只允许改 status 字段**，禁止删条目/改描述——防"提前宣布完工"。落在 vault 根。
- 工时估算与分批逻辑不变。

### C5. phases/07-implement.md（实施 → wave 调度 + 上下文纪律 + 可选 Agent Teams）
- **三路固定并行 → wave 依赖调度**（学 GSD execute-phase.md）：按 beads 依赖图把任务分组成 waves——wave 内并行、wave 间串行；开工判定用 `bd ready`（列出无未完成 blocker 的任务）而非提示词约定。
- **上下文预算纪律**（学 GSD）：主会话只做协调（目标占用 ≤40%，不粘贴代码 diff 进主会话）；每 task 子 agent 全新上下文，只带 constitution + INDEX + 该任务 + 相关 steering；diff 与任务文本用**文件句柄传递**（学 superpowers v6 file-based handoffs），不粘贴进 prompt。
- **失败尝试记录**：vault 根维护 `failed-attempts.md`，每次尝试失败的方案（做了什么/为什么不行）追加一条；每个新 task agent 的 prompt 里注入与其任务相关的条目，防止多 agent 重复踩坑。
- **每任务完成即更新**：beads 状态 + feature-ledger.json 对应条目（验证通过才许改 passing）。
- **可选执行后端 Agent Teams**（新小节，标注 experimental）：条件=PM 显式要求或任务数 ≥15 且模块边界清晰。规格：env `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`；Windows 用 in-process 模式（split-pane 不支持 Windows Terminal）；3-5 teammate、每人独占一片文件、5-6 任务；teammate 先进 plan mode、lead 按 constitution 批准后才准写；**TaskCompleted hook exit code 2 = 七条质量红线的机器强制**（不达标任务无法标记完成）；已知坑：task status 可能滞后卡死依赖→人工改状态兜底；token 按 teammate 数线性增长。每任务 GAN 审查保留（superpowers v6 核验结论：每任务审查+末尾整分支深审并存，不是二选一）。
- 详细操作引用新文件 integrations/agent-teams.md 与 integrations/beads.md。

### C6. phases/10-verify.md（五层 → 六层验收）+ 新建 integrations/dependency-cruiser.md
- 插入 **L3.5 确定性架构门禁**（在 L3 静态检查之后）：JS/TS 项目跑 dependency-cruiser（循环依赖 / 模块边界违规 / 孤儿模块 / 生产代码依赖 devDependencies），规则文件 `.dependency-cruiser.cjs` 按 ADR 翻译生成；exit code 非零=门禁失败（计入 R3 重试）。非 JS/TS 项目此层降级为"跳过并记录"。
- L1 契约验收改为：**feature-ledger.json 全绿检查**是通过前提（还有 failing 条目=验收不通过，无论测试跑没跑过）。
- integrations/dependency-cruiser.md（新建）：安装（项目 devDependency，Node 22+）、初始化、「ADR 决策 → 规则」翻译对照表（例：ADR"UI 层不得直接访问数据层"→ forbidden 规则 from ui to data）、常用规则模板、与 Phase 3 ADR 和 Phase 10 L3.5 的接口。注明 eslint-plugin-boundaries 是独立第三方互补项目（非配套）。

### C7. phases/02-prd.md（GAN 前移到规格层）
- PM 关卡前新增 **spec 层对抗辩论轮**：GAN 引擎（复用 integrations/gan-engine.md）在需求本身上跑一轮——怀疑视角专查：伪需求（解决不存在的问题）、边界缺失（没说清不做什么）、与 `openspec/specs/` 现状真相源的冲突（若存在该目录，必须先读相关域的 spec 再审）。产出进 02-prd-gan/。调研结论：对抗式规格审查在全生态是空白，这是 v5→v6 的独家优势前移。
- PRD 起草时：若 `openspec/specs/` 存在，相关域 spec 是必读输入（防止 PRD 与系统现状打架）。

### C8. OpenSpec 生命周期接线（3 个文件小改 + 1 个新文件）
- phases/04-architecture-and-api.md：架构/API 变更同时写成 `openspec/changes/<change-id>/` delta 提案（ADDED/MODIFIED/REMOVED 三段式，RFC2119 SHALL + Given/When/Then）；`openspec validate` 过结构检查。
- phases/11.5-sync.md：漂移检测**双向化**——(a) 原检测型扫描保留；(b) 新增 converge 方向（学 spec-kit）：代码现状 vs spec 差距 → 生成补课任务写入 beads；(c) 迭代收尾执行 `openspec archive`：changes/ 合并进 specs/（ADDED 追加/MODIFIED 替换/REMOVED 删除），archive/ 留审计史。
- phases/12.5-morning-review.md：复盘 4 步清单追加 3 项确认——feature-ledger 全绿、openspec archive 已执行、beads 无悬挂 in_progress 任务。
- integrations/openspec.md（新建）：init、specs/ 按域目录化（auth/ payments/ 或按 bounded context）、delta 三段式、validate、archive、与 vault 双轨分工声明；警示：v1.0 是破坏性重写（2026-01 前教程全过期）、Stores 跨 repo 功能是 very early beta 勿重度依赖。

### C9. integrations/beads.md（新建）
bd init / create（含依赖类型 blocks/parent-child/discovered-from）/ bd ready / bd prime（新会话注入工作上下文）/ bd remember（跨会话洞察）；worktree 并行场景 hash ID 防撞号（docs/WORKTREES.md 覆盖此用例）；**运维警示**：锁版本（schema 迁移频繁，升级前备份 .beads）、embedded Dolt 默认单写者（多写者并发需 server 模式跑 dolt sql-server，v6 默认场景用单写者+wave 串行写即可）；仓库现址 gastownhall/beads。

### C10. integrations/agent-teams.md（新建）
完整试点手册：启用方式、Windows in-process、lead/teammate 分工、plan approval 流程、TaskCompleted/TeammateIdle/TaskCreated 三 hook 与七条红线的映射表（exit 2=打回）、subagent 定义复用（仅 tools/model 生效，skills/mcpServers 不生效）、已知限制（/resume 不恢复、一会话一团队、不可嵌套、status lag 卡死预案）、成本模型（线性、3-5 teammate 起步）、**experimental 风险声明**（v2.1.178 移除过 TeamCreate/TeamDelete、team_name 字段已 deprecated——绑定要浅，坏了退回 wave 子 agent 模式）。

### C11. 收尾文件小改
- reference/tool-inventory.md：加 6 项新工具（OpenSpec / beads / dependency-cruiser / Serena[可选未装] / security-guidance 插件 / superpowers v6.1.1 插件版），各一行用途+phase 映射。
- phases/03-impact.md：影响面分析加 Serena（若已配置 MCP）：find_referencing_symbols 做编译器级引用查找，与 CodeGraph 互补（CodeGraph 管图谱/影响面，Serena 管精确符号；CodeGraph 已知常量追不到、中文 query 空）；ADR 产出加一步"可翻译为 dependency-cruiser 规则的决策，标注出来供 Phase 10 用"。
- ARCHITECTURE.md / README.md：名称改 v6、加一句定位（系统级试测版，与 v5 并存）、顶层导航加 V6-DESIGN.md。
- 全文件扫尾：涉及"17 阶段"的表述改"18 阶段"（加了 6.5）；"五层验收"改"六层验收"；RULES.md 引用改为 constitution.md + steering/（注意 Phase 6/7 的强制阅读清单）。

## 施工纪律（所有改写 agent 必须遵守）

1. **外科手术**：只改设计文档点名的内容，保持既有文档的中文风格、emoji 用法、表格习惯；不顺手重排无关段落。
2. **PM 视角**：对 PM 暴露的表述用业务名 + emoji，禁止裸 Phase 编号（映射进 MANIFEST）。
3. **事实纪律**（核验员纠正过的错误不许再犯）：Claude Code 不读 AGENTS.md（用嵌套 CLAUDE.md）；官方 ralph-loop 插件是同会话循环不做新鲜上下文（v6 不集成它）；superpowers v6 保留每任务审查（删的是末尾重复 re-review）；Agent Teams 是 experimental；beads 默认单写者。
4. **降级而非失败**：所有新工具集成都写清"若未装/不可用→降级路径"（与 v5 一贯风格一致）。
