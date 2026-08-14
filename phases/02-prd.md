# 📝 PRD 撰写

> 内部编号：Phase 2  |  ⛳ PM 关卡 1  |  独立命令：/u-prd
> 模式：💬 PM 必参与 + GAN
> v4 含 GAN 钩子（已删除"批数跟进问"，工时估算下放到 Phase 6 自动估算）

## 目标
把 Phase 1 的需求 1-pager 扩展为完整 PRD（产品需求文档），覆盖背景、目标、用户故事、功能清单、验收标准、风险，确保后续架构/开发有据可依。这是**第一个 PM 关卡**（**v4 共 2 个 PM 关卡**：本 phase + Phase 12.5 早晨复盘）。

## GAN 钩子

**🆕 v6：本 phase 共两轮 GAN**——① Step 2 起草轮（查 PRD 文案质量，即本节）；② Step 5 spec 层对抗辩论轮（查需求本身，见 Step 5）。两轮共用 `iteration-vault/02-prd-gan/` 目录。

本 phase 的 Step 2 起草 PRD 时调用 GAN 引擎：
- 任务类型：`prd-writing`
- 输入：01-clarified-requirement.md + 01.5-user-research.md + templates/prd.md
- 输出路径：`iteration-vault/02-prd-gan/`
- 默认 N=5（含早退）
- 失败 fallback：单 gen + Karpathy 自检
- 后续行为：
  - pass → final.md 作为 PRD 提交给 PM 关卡 1
  - needs_improvement → 提交但标记 + PM 在关卡知情
  - degraded → autonomous-decisions.md 留痕 + 继续

## 输入
- `iteration-vault/01-clarified-requirement.md`
- `iteration-vault/01.5-user-research.md`（**🆕 v2 必读** — 3 个用户画像 + 痛点 ranking + 用户心智隐形 5 字段。若 Phase 1.5 被跳过，PRD 第 3、3.5、4、7.4 节会显性标"假设性"待 12.5 早晨复盘真人验收）
- `<project-context>.md`（项目自定，含隐形信息显性化要求 / 合规约束如有，**v2 含用户心智维度**）
- `<project-positioning>.md`（项目自定，含项目合规要求约束如有）
- `templates/prd.md`（PRD 模板，**v2 含 3.5 用户旅程强制段 + 7.4 用户心智隐形必填段**）
- `openspec/specs/<相关域>/`（**🆕 v6 条件必读** — 若项目存在 `openspec/specs/` 目录，它是"系统当前行为"的真相源；起草前必须先读本次需求相关域的 spec，防止 PRD 与系统现状打架。目录不存在 → 跳过，不影响流程）

## 工作流（5 步）

**Step 1：调 /autodev-ideation 做领域思考**
触发：`/autodev-ideation <feature-name>`。
**适配重点**：调用前先把 PRD 中的产品与目标用户上下文（如有）喂给它，让它以该领域为前提思考，而不是泛泛而谈。

输入给 /autodev-ideation 的前置 prompt：
```
背景：本次需求服务于 [PRD 中的产品与目标用户]。
约束：按启动时检测到的项目实际技术栈；项目合规要求（如有）要求隐形信息显性化。
请基于该领域思考本需求的：
- 产品形态可能性（短 / 中 / 长 3 个版本）
- 与同类竞品的差异点
- 目标用户最在意的功能切片
```

**Step 2：套用 templates/prd.md 起草（v2 用户视角强化版）**
Read `templates/prd.md`，按模板逐段填充。**🆕 v6**：若 `openspec/specs/` 存在，第 2 节（非目标）与第 9 节（风险）须对照相关域 spec 现状写——凡与现状行为有出入的点必须显式写出（改现状 or 兼容现状），不允许沉默冲突：

1. **背景 & 问题描述**：从 01 文件继承
2. **目标 & 非目标**：明确做什么、明确不做什么
3. **目标用户 & 场景**：**强制引用** 01.5-user-research.md 的 3 个画像（不允许 PM 凭空写角色名，须引用 01.5 画像）
3.5. **🆕 用户旅程**（强制段）：复制 01.5 的 mermaid 图（当前 vs 新功能后），列关键改善点
4. **核心用户故事**：每条挂证据来源（频次×强度 / 工单 / 访谈），不允许空挂"As a... I want..."
5. **功能清单**：必做 / 可做 / 不做 三档，**P0 必须挂用户痛点 ranking**
6. **验收标准 (AC)**：每个功能点至少 3 条可测试条件
7. **隐形信息显性化**（**四维**强制段）：
   - 7.1 业务规则（七字段）
   - 7.2 人工保留点
   - 7.3 数据来源 & 置信度
   - 7.4 **🆕 用户心智隐形**（5 字段，来自 01.5）：通用的"用户没说但在意 / 上次不爽场景 / 决策暗信号"对任何产品都适用；其中"用户对 AI 的期待 / AI 微表情"等 **AI 期待相关子字段（仅 AI 原生项目）**，非 AI 项目可填 N/A 或跳过
8. **指标 & 度量**：怎么知道做对了？
9. **风险 & 依赖**：技术/合规/业务三类
10. **里程碑（粗）**：留给 Phase 6 细化

**Step 3：调 product-sprint-prioritizer 优先级复核**
用 Agent 工具调 `product-sprint-prioritizer`，专门校 PRD 的"必做/可做/不做"分档是否合理，并给出本迭代建议范围。

**Step 4：调 docx 双格式输出**
Phase 2 是 PM 关卡，PRD 要给 PM 易读形式：
- 主版本：`iteration-vault/02-PRD.md`（Claude 用）
- 副版本：`iteration-vault/02-PRD.docx`（PM 在 Word 里读、改批注）

**Step 5（🆕 v6）：spec 层对抗辩论轮（PM 关卡前必跑）**
PRD 提交 PM 之前，再调一次 GAN 引擎（复用 `integrations/gan-engine.md`）。与 Step 2 起草轮不同，本轮对抗的对象不是文案质量，而是**需求本身**——问题在写代码前最便宜的时刻暴露：
- 任务类型：`spec-debate`（role-router 未注册该类型时按其 fallback 机制走 `prd-writing` 配置，但怀疑视角以下表三维为准，随调用覆写传入）
- 输入：02-PRD.md 草稿 + 01-clarified-requirement.md + `openspec/specs/<相关域>/`（若存在，**必须先读再审**）
- 怀疑视角专查三类问题：

| 检查维度 | 怀疑者问什么 |
|---|---|
| 🕳️ 伪需求 | 这是在解决真实存在的问题，还是想象出来的问题？证据（01.5 痛点 ranking / 工单 / 访谈）撑得住吗？ |
| 🚧 边界缺失 | PRD 说清"不做什么"了吗？非目标是空泛一句话，还是可判定的边界？ |
| ⚔️ 与现状冲突 | 与 `openspec/specs/` 相关域 spec（系统当前行为真相源）有没有打架？（specs/ 不存在 → 本维度记"跳过"） |

- 输出路径：`iteration-vault/02-prd-gan/`（与 Step 2 起草轮同目录，文件加 `spec-debate-` 前缀）
- 🚨 **接 R5 红线**：本轮判出 **critical 级伪需求 / 边界缺失 / AC 自相矛盾** → 触发 **R5「意图/规格歧义」**（见 `reference/escalation-redlines.md`）：夜间自治中 **escalate 叫醒 PM，不自行选一种解读推进**；PM 在线时直接在关卡呈现。needs_improvement 级（未达 critical）走下方常规修复即可。
- 后续行为：
  - pass → 进 PM 关卡 1
  - needs_improvement → 修 PRD（重跑 Step 2 相应段）后进关卡，问题清单附在给 PM 的摘要里（PM 在关卡知情）
  - degraded（GAN 引擎不可用）→ 降级为单 agent 按上表三维怀疑自检，autonomous-decisions.md 留痕 + 继续

> 为什么值得多跑一轮：对抗式审查前移到规格层，是 v6 相对全生态的独家动作（2026-07 调研结论：spec 层对抗审查在开源生态是空白）。

## 产出

**主文件**：`iteration-vault/02-PRD.md` + `02-PRD.docx`

**对 PM 的摘要**（必须在调 AskUserQuestion 前给出）：
```
PRD 已完成（路径：iteration-vault/02-PRD.md，Word 版同目录）。
核心要点：
1. 本次将做 [X、Y、Z] 三件事，不做 [A、B]
2. 隐形信息已显性化：[关键人工保留点 1-2 个]
3. 主要风险：[1-2 个待 PM 决策]
4. 预计涉及前端/后端/数据库 [若干] 个模块（影响面在 Phase 3 详查）
5. 🆕 spec 层辩论结论：[pass / 遗留问题清单（伪需求嫌疑 / 边界缺口 / 与现状冲突点）]
```

## ⛳关卡处理（关键）

**🆕 v6：本关卡只留"意图对齐"（这是不是我想要的），不含技术三条自检。** Karpathy 三条技术自洽性（Simplicity / Surgical / Goal）**不再让 PM 勾选**——它们是 PM 判不了的技术判断，已由本 phase 的**双轮 GAN 覆盖**（Step 2 起草轮查文案质量、Step 5 spec-debate 轮查需求本身）。PM 关卡表只问一件事：这份 PRD 是不是我想要的方向。

调用 `AskUserQuestion`，唯一一个问题：
```
"PRD 是否通过，可以进入架构设计阶段？"
选项：
- ✅ 通过 — 我看完了，没问题，进入下一阶段
- 🔄 局部修改 — 大方向 OK，但需要改 [我会写出具体点]
- ❌ 完全重做 — PRD 方向不对，需要重新沟通
```

**PM 选 🔄**：要求 PM 用文字写出具体改动点（功能加减/AC 调整/边界变更），本 skill 重跑 Step 2-3，再次生成 PRD，再次确认。
**PM 选 ❌**：回到 Phase 1 重新澄清。
**PM 选 ✅**：直接进入 Phase 2.5 brainstorm。

## 失败回退
- 若 PRD 写出来 PM 反复修改 3 次以上 → 暂停，建议 PM 与 brainstorming + product-sprint-prioritizer 单独深聊
- 若 PRD 涉及法律/合规风险 → 在 Step 3 之后追加调 `support-legal-compliance-checker` agent

---

## Standalone 模式

可独立触发：`/u-prd "<feature>"`
不依赖前置 vault（如无 iteration-vault/，主线程会自动创建一个简化 vault）。
适合：PoC 期 / 只想出文档不写代码。
输出：`iteration-vault/<date>-<title>/02-PRD.md` + docx 副本。
任何 GAN FAIL → 同时写 DEBUG-TRACE.md。
跳过下游 phase（不自动启动夜间模式），等 PM 后续命令。
