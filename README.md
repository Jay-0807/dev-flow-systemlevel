# Universal Coding Project Development Skill v6

> **通用代码项目开发工作流编排器 v6（系统级试测版）** — 一句话需求，自动走完 18 阶段完整开发流水线。
> 业务无关 · 技术栈无关 · 为 [Claude Code](https://docs.claude.com/en/docs/claude-code) Skill 体系设计。
> **v6 定位**：v5 + 系统级基础设施层（OpenSpec 规格真相源 / beads 持久任务图 / dependency-cruiser 确定性门禁 / Agent Teams 试点），与 v5 并存、互不调用——日常中小需求请继续用 v5。施工图与变更记录见 [`V6-DESIGN.md`](V6-DESIGN.md)。

PM 或开发者用一句话描述需求，这个 skill 自动编排「想法 → PRD → 架构 → 设计 → 实施 → 测试 → 上线 → 监控」完整闭环。全程**只在 2 个关键节点**找你拍板（📝 PRD + ☀️ 早晨复盘），其余阶段 autonomous 自治、可过夜跑。

它把行业最佳实践 + [autodev-skills](https://github.com/Leooo-Huang/autodev-skills) 实证设计 + Karpathy 的 4 条 LLM 编码原则，固化成一套可从单一入口跑通的自动编排。

---

## ✨ 它解决什么问题

传统「让 AI 写代码」常见的痛点：

- 一次性丢需求给 AI，**中间过程不可控**，出来的东西经常跑偏；
- 缺少 PRD / 架构 / 验收等**工程化关卡**，质量靠运气；
- AI 容易**偷懒**（占位实现、跳过边界条件、顺手优化无关代码）；
- 每轮迭代**失忆**，上轮修过的坑这轮重新踩。

这个 skill 用「**文档先于代码 + 双关卡守门 + AI 对抗式互审 + 跨迭代经验召回**」把上面每一条都补上，让非技术背景的 PM 也能驱动一个**接近正经研发团队**的开发流程。

---

## 🚀 快速开始

### 1. 安装（作为 Claude Code Skill）

把本仓库克隆到 Claude Code 的 skills 目录即可：

```bash
# macOS / Linux
git clone https://github.com/Jay-0807/dev-flow-systemlevel.git \
  ~/.claude/skills/dev-flow-systemlevel
```

```powershell
# Windows (PowerShell)
git clone https://github.com/Jay-0807/dev-flow-systemlevel.git `
  "$env:USERPROFILE\.claude\skills\dev-flow-systemlevel"
```

重启 Claude Code 后，skill 会被自动发现并按 `SKILL.md` 的 `description` 触发。

### 2. 触发（⚠️ v6 触发隔离，防止与 v5 抢触发）

v6 **仅在下列情况触发**：

- 明确说「**用 v6**」「**v6 跑**」「**系统级项目**」「**大项目流水线**」；
- 或工作目录已存在 `openspec/` 目录（说明该项目已归 v6 管辖）。

其余一切日常中小需求默认走 v5 原版（`dev-flow-standard`）。也可显式调用：`/dev-flow-systemlevel`

### 3. 不该触发的场景

- **日常中小需求**（「加个功能」「修个 bug」）→ 用 v5 原版
- 只是**问问题**（"X 是什么"）→ 直接答，别走流水线
- 只想跑 **1 行 PoC** → 直接动手就行
- 在做**调研 / 写文档 / 做 PPT** → 用对应的专门 skill

---

## 🧭 18 阶段工作流

```
💬 需求澄清 ─▶ 👥 用户研究 ─▶ 📝 PRD 撰写 ⛳关卡1(PM)
                                          │
        ┌─────────────────────────────────┘
        ▼   🌙 夜间模式区（PM 离场，仅 5 条红线 escalate，可过夜分批）
   💡 方案发散 ─▶ 📐 影响面分析+ADR ─▶ 🏗️ 架构与接口设计 ─▶ 🎨 界面设计
        │                                                       │
        ▼                                                       ▼
   📚 设计压缩成开发地图 ─▶ 📋 任务拆解 ─▶ 🔎 设计一致性核对 ⛔ ─▶ ⌨️ 代码实施 ─▶ 🧹 代码债扫描
        │                                                       │
        ▼                                                       ▼
   🔍 多路审查 ─▶ 🛡️ 上线前质量检查(六层验收) ─▶ 📢 发布说明 ─▶ 🔄 漂移检测
        │
        ▼
   🚀 git 发版 ─▶ 🌅 递交摘要
        │
        ▼
   ☀️ 早晨复盘 ⛳关卡2(PM) ─▶ ✅ merge / 🔄 局部redo / ❌ 整体重做 / ⏸ 推下夜
```

> 完整带内部编号（Phase 0–13）的版本、每阶段输入输出一览表见
> [`ARCHITECTURE.md`](ARCHITECTURE.md) 和 [`phases/MANIFEST.md`](phases/MANIFEST.md)。

**核心特点**：PRD ⛳ 通过后**一气呵成自动跑到 🚀 git 发版**，PM 第二天早上回来只需走 ☀️ 早晨复盘关卡验收。不存在 fast-track / standard / manual 多模式，就这一条路径。

---

## 🧱 12 大模块

| # | 模块 | 做什么 | 位置 |
|---|------|--------|------|
| 1 | **API 整理** | UI 反推 API + 存量审计 + 文档导出 + 跨迭代注册表 | `phases/04-architecture-and-api.md` §2 |
| 2 | **夜间模式** | 重命名 + 早晨复盘 + 决策回放 + 跨夜分批 | `night-mode.md` · `decision-replay.md` · `night-mode-batching.md` |
| 3 | **Autopilot** | AI 主动捡需求自动跑（5 connector + 12 状态机 + 6 安全闸） | `autopilot/` |
| 4 | **GAN 引擎** | AI 对抗式互审：1 生成 + 1 怀疑 reviewer + 4 维评分 + PIVOT 重写 | `gan-engine/` |
| 5 | **文档压缩** | 把厚设计文档压成 INDEX + constitution + steering（"地图不是摘要"） | `phases/05.9-compress.md` |
| 6 | **方案发散** | DIVERGE 3–5 方案 → EVALUATE 4 维 → CONVERGE 选最优 | `phases/02.5-brainstorm.md` |
| 7 | **六层验收** | 契约 / 红线编号 / 静态 / 架构门禁 / 运行时 / acceptance | `phases/10-verify.md` |
| 8 | **漂移检测（双向）** | 文档↔代码比对 + converge 补课任务 + openspec archive | `phases/11.5-sync.md` |
| 9 | **规格真相源** 🆕 | `openspec/specs/` 记"系统现在是什么行为"，与 vault 流程史双轨分工 | `integrations/openspec.md` |
| 10 | **持久任务图** 🆕 | beads 跨会话依赖图 + `bd ready` 机器判定 + feature-ledger 防提前宣布完工 | `integrations/beads.md` |
| 11 | **确定性门禁** 🆕 | dependency-cruiser 把 ADR 翻译成机器可查的架构规则（L3.5） | `integrations/dependency-cruiser.md` |
| 12 | **平台原生执行层** 🆕 | Agent Teams 试点（experimental）+ security-guidance 插件 | `integrations/agent-teams.md` |

---

## 🛡️ 2 个 PM 关卡 + 5 条红线

只在两处需要 PM 拍板，其余全自治：

- **⛳ 关卡 1 — 📝 PRD**：三选项确认（✅ 通过 / 🔄 局部改 / ❌ 重写），过 GAN 引擎 + Karpathy 4 原则自检。
- **⛳ 关卡 2 — ☀️ 早晨复盘**：4 步结构化清单（决策审计 / 审查 should-fix / 用户验收 / Karpathy 违规）+ 4 选项收尾。

夜间自治期间，只有撞上 **5 条红线**才会把 PM 叫醒：

| 红线 | 触发条件 |
|------|----------|
| **R1** | 重大架构冲突 / vendor lock-in / breaking change |
| **R2** | 安全 must-fix 超阈值（阈值按 RISK 分级，SSOT 见 [`reference/escalation-redlines.md`](reference/escalation-redlines.md) §R2：Risk=✅→must-fix≥1 或 CVSS≥7；Risk=⚪→must-fix≥3 或 CVSS≥9）|
| **R3** | 上线前六层验收重试 3 次仍挂 |
| **R4** | 必须删除既有功能 / 漂移检测 ERROR 级 |
| **R5** | 意图/规格歧义（GAN spec-debate 判 critical 伪需求/边界缺失/AC 矛盾 / PRD 字面与架构现状根本冲突需臆测意图 / 同一 AC 返工≥2 次疑意图偏差）|

---

## 🧠 内置原则：Karpathy 4 条 LLM 编码准则

所有阶段默认遵守（完整版见 [`principles/karpathy-llm-coding.md`](principles/karpathy-llm-coding.md)）：

1. **Think Before Coding** — 显性化假设、给多种解释、必要时 push back，不默默推进
2. **Simplicity First** — 最少代码解决问题，反过度工程 / 反预留扩展 / 反多余抽象
3. **Surgical Changes** — 只改任务必需的部分，不顺手优化无关代码
4. **Goal-Driven Execution** — 给可验证的成功标准而非指令清单，循环迭代直到达成

---

## 🔌 编排（不替代）的本机资源

这个 skill 是**编排器**，优先调度本机已装的 skill / MCP，而非重复造轮子。缺失时对应阶段**降级而非失败**：

- **Skills / 插件**：superpowers v6.1.1 插件版（brainstorm / writing-plans / file-based handoffs）· adr-skill · review / security-review · security-guidance 插件 · release-please · `/autodev-*`
- **MCP**：Figma（界面设计）· Playwright（运行时验收）· Sentry（监控）· Notion（用户研究 / autopilot）· GitHub（发版）· CodeGraph（影响面 / 调用图 / 漂移验证，条件式）· Serena（符号级引用，可选）
- **CLI（v6 新增）**：OpenSpec（规格真相源）· beads / bd（持久任务图）· dependency-cruiser（架构门禁，按项目安装）

完整清单见 [`reference/tool-inventory.md`](reference/tool-inventory.md)。

---

## 📂 目录结构

```
SKILL.md                  ← 主入口（先读这个）
ARCHITECTURE.md           ← 5 分钟看懂全貌
V6-DESIGN.md              ← 🆕 v6 施工图 + 永久变更记录
phases/                   ← 每个步骤一个文件 + MANIFEST.md（18 步 I/O 一览表）
gan-engine/               ← AI 对抗式互审引擎（quality-redlines.md 是红线 SSOT）
autopilot/                ← AI 主动捡需求模式（独立入口，非默认）
integrations/             ← 12 个外部能力内化（v6 新增 openspec / beads / dependency-cruiser / agent-teams）
principles/               ← Karpathy 4 LLM 编码原则
reference/                ← slash 命令表 / 项目类型路由 / 工具清单 / 红线判定
templates/                ← 15 个产出模板（PRD / API spec / RUN-LOG / ...）
night-mode.md             ← 夜间自动跑机制
gates.md                  ← PM 关卡 + 5 红线 escalation
decision-replay.md        ← 决策回放 checkpoint
```

支持 **3 种项目类型自动路由**（Web 全栈 / B 端 SaaS / AI 原生应用），按类型注入不同默认，详见 [`reference/project-type-router.md`](reference/project-type-router.md)。

---

## 🆚 与业务特化姊妹版的区别

本 skill（universal）是**纯通用版，不注入任何业务上下文**，适用于任何代码项目。

作者另有一个 `firefly-web-os-orchestrator-skill` 是**业务特化版**（绑定特定项目的业务哲学 / 客户 / 协议），仅在该项目目录下使用。两者是**兄弟关系、不互相调用**，靠工作目录特征（如 `project.config.yaml`）自动区分。

---

## ⚠️ 限制与反方观点

- **不是银弹**：18 阶段适合「正经迭代」，1 行 PoC 直接动手更快；日常中小需求请用 v5。
- **v6 平台原生执行层是 experimental**：Agent Teams 曾发生破坏性变更（v2.1.178 移除过工具）——绑定要浅，坏了退回 wave 子 agent 模式（见 [`integrations/agent-teams.md`](integrations/agent-teams.md)）。
- **依赖本机资源**：superpowers / adr-skill / 各 MCP 缺失时对应阶段降级。
- **AI 项目分支不完整**：Langfuse 等 trace/cost 能力部分仍需 Web UI。
- **自治有风险**：5 红线 + 早晨复盘是兜底，PRD 表达模糊仍可能偏离 → 在需求澄清/PRD 阶段充分对齐最关键。
- **GAN 引擎有 token 成本**：标准迭代 ~214 次调用，完整迭代 ~380 次；可关闭部分阶段的 GAN 省约 30%。

---

## 📖 进一步阅读

| 想了解 | 看这个 |
|--------|--------|
| v6 为什么存在 / 施工图 | [`V6-DESIGN.md`](V6-DESIGN.md) |
| 5 分钟全貌 | [`ARCHITECTURE.md`](ARCHITECTURE.md) |
| 18 步输入输出一览 | [`phases/MANIFEST.md`](phases/MANIFEST.md) |
| 防偷懒规则（红线 SSOT） | [`gan-engine/quality-redlines.md`](gan-engine/quality-redlines.md) |
| 过夜跑机制 | [`night-mode.md`](night-mode.md) |
| 关卡 + 红线细节 | [`gates.md`](gates.md) |
| Autopilot 完整说明 | [`autopilot/README.md`](autopilot/README.md) |

---

<sub>一个为 Claude Code Skill 体系打造的个人项目。设计上整合了 [autodev-skills](https://github.com/Leooo-Huang/autodev-skills) 的实证方法、Andrej Karpathy 的 LLM 编码原则与 OWASP LLM Top 10 安全清单。</sub>
