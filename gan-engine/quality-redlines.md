# Quality Redlines — 7 条质量红线（学 autodev）

> **来源**：直接借鉴 `Leooo-Huang/autodev-skills` 的 `autodev-shared/checklists/quality-redlines.md`，通用化后嵌入。
> **作用**：所有跑 GAN 的 reviewer 必检的硬约束。命中任一 → 对应 4 维打分项 ≤ 3 分（自动 FAIL）。
> **触发方式**：reviewer-skeptical.md prompt 把本文件全文嵌入 reviewer prompt。
> **⚠️ 命名空间声明**：本文件 R#（R1-R9）为**质量红线系列**（R5 = OSS 复用优先），与 `reference/escalation-redlines.md` 的**升级红线 R#**（R5 = 意图/规格歧义）是**两套独立命名空间，勿混淆**——同名不同义。

---

## ⚠️ SSOT 使用约定（重要）

本文件是**质量红线的唯一权威**。其他任何文件（generator.md / reviewer-skeptical.md / phases/10-verify.md / templates/）**严禁复述红线内容**，只能：
- 写一行 reference（"详见 gan-engine/quality-redlines.md"）
- 或使用动态注入占位符 `{{REDLINES_FULL_TEXT}}`（主线程在 spawn agent 前会把本文件内容塞入）

**新加 / 改一条红线的标准流程**：
1. 只改本文件
2. 其他文件自动生效（动态注入机制）
3. 不需要改 generator.md / reviewer-skeptical.md / 10-verify.md / templates 任何一个

**违反 SSOT 的迹象**：grep "R1 占位符" 或 "R2 mock" 等具体红线名出现在非本文件 → 必须删除复述、改为 reference 或占位符。

**好处**：PM 想加新红线（如 R10 "禁止空 catch"）从"改 5 处 30 分钟"变成"改 1 处 5 分钟"，且永远不会出现 GAN 检查和验收检查标准不一致。

---

## ⚙️ 硬判红线下沉 L3（GAN 不再概率审 R1/R6/R7）

**判断**：R1（占位符/TODO）、R6（前端 icon）、R7（未验证环境断言）是**可 grep / eslint 确定性硬判**的——同源 LLM 概率审这几条既慢又易误报（尤其 R2 已见 30+ placeholder 误报的教训）。

**下沉规则**：
- **R1 / R6 / R7 由 Phase 10 L3 exit code 确定性阻塞**（grep / eslint 规则命中即 fail，退出码非 0 阻塞实施），GAN reviewer **不再概率审这三条**——减误报、提速。
- **GAN 只留 R2 / R3 / R5 类语义判断**：R2（mock 替代，需判上下文是否测试文件）、R3（降级语言，需判"偷工" vs "记录真实技术现实"）、R5（OSS 复用，需判是否真有成熟 OSS + 成本对比）——这三条靠正则判不准，必须 LLM 语义裁量，保留在 GAN。
- **降级路径**：Phase 10 L3 工具链未装 / 不可用（无 eslint 或 grep 环境受限）→ 回退让 GAN reviewer 概率审 R1/R6/R7 作兜底，并在 trace.md 标 `L3_downshift_fallback: R1/R6/R7`。

> 下面每条红线段首标注了「判定归属」：`L3 硬判` = 下沉 Phase 10，GAN 跳过；`GAN 语义` = 保留在 GAN reviewer。

---

## R1：禁占位符实现

> **判定归属：L3 硬判**（grep TODO/FIXME/HACK/XXX/stub + 空函数体 → Phase 10 L3 exit code 确定性阻塞；GAN reviewer 不再概率审本条）

**触发样例**：
- 代码中出现 `TODO` / `FIXME` / `HACK` / `XXX` / `stub` 字样
- 空函数体（`def foo(): pass` / `function foo() {}`）
- `NotImplementedError` / `throw new Error("not implemented")`
- 硬编码空集合作主数据（`return []` / `return {}` 而真实场景应有内容）
- 返回硬编码假数据（`return { id: 123, name: "test" }`）

**例外**：
- 单元测试里的 mock 不算（mock 本就该是假的）
- 注释里说明的待办（如 `// see issue #42 for follow-up`）不算
- 类型定义文件（`.d.ts` / type-only 文件）允许空实现

**autodev 原话**：
> "Blocks code containing TODO/FIXME/HACK/XXX/stub markers, empty function bodies, NotImplementedError, or hardcoded empty collections as primary data sources."

**reviewer 检查方法**：
- grep 关键词 → 报具体 file:line
- 看函数体是否真有逻辑

**违规处置**：该维度（通常是"完整性"）自动 ≤ 3 分 + 输出违规位置 `R1-XXX: <file>:<line>`

---

## R2：禁 mock 替代

> **判定归属：GAN 语义**（需判上下文是否测试文件 / Storybook / HTML placeholder 合法用法，正则判不准，保留在 GAN reviewer）

**触发样例**：
- 变量名含 `mock` / `dummy` / `fake` / `placeholder` / `sample` 但不在测试文件
- 设计中标"调实 API"但代码用 `Promise.resolve({...})` 或硬返回
- `fetch()` 被替换成模拟函数（除非在 jest.mock 块内）
- API client 文件存在但调用点用本地数据替代

**例外**：
- 测试文件（`*.test.ts` / `*.spec.ts`）内允许
- Storybook stories 内允许
- 显式开发用 mock 服务（如 `msw` 配置文件）允许
- **HTML/JSX `placeholder` 属性是 HTML 标准 attribute，非 mock 数据**（如 `<input placeholder="例如：100" />`、`<textarea placeholder={...}>`、`<Field placeholder="..." />`）
- **TypeScript 字段/枚举值为 `placeholder` 作为合法语义来源标签**（如 `labelSource: 'placeholder'`、`field.constraints.placeholder`、`PlaceholderEnum.X`）— 这是"用 placeholder 文字推断 label"的合法元数据
- CSS 选择器 `::placeholder` 是 CSS 标准伪元素
- 文档/i18n key 名为 `placeholder_text` 之类的合法 key

**reviewer 检查方法**：
- grep `mock|dummy|fake` 必须**作为变量名 / 函数名前缀或独立 identifier** 出现（如 `mockUserData` / `getFakeOrders()` / `dummyResponse`）才算违规
- ⚠️ **不要单独 grep `placeholder` 字符串**：HTML/JSX/CSS 大量合法使用，会产生 30+ 误报。仅当变量名为 `placeholderXxx` 且非 input 相关上下文时才标违规
- 检查 fetch / axios 调用点是否真发请求

**违规处置**：该维度（通常是"鲁棒性"或"完整性"）自动 ≤ 3 分 + `R2-XXX`

---

## R3：禁降级方案 / 降级语言

> **判定归属：GAN 语义**（需判"偷工" vs "记录真实技术现实"——有 why + 外部引用即例外，靠 LLM 语义裁量，保留在 GAN reviewer）

**触发样例**：
- 注释含"暂时" / "先用" / "for now" / "later" / "as a workaround"
- PRD / 任务描述含上述语言（**这是设计阶段的 R3，不止代码**）
- 代码使用的库版本与 design.md 标的版本不一致（降级版本）
- 实际实现的功能 < PRD 标的功能（"先做一半"）

**autodev 原话**：
> "Enforces alignment between codebase libraries and design.md specifications; blocks plans containing 'for now/暂时/先用/workaround' language."

**例外**（区分"偷工" vs "记录真实技术现实"）：
- **注释中描述真实技术 workaround**（非偷工，是不可避免的技术现实）：
  - 含明确的"why"解释（如 `* The canonical workaround for React's controlled input is...`）
  - 含外部引用（issue # / RFC / MDN link / 浏览器 bug ID）
  - 工程师从注释能看出"这不是偷懒，是必要妥协"
  - 例：`// We deliberately don't call /v1/models — that would require...`
- **user-facing 文案描述外部系统暂时性行为**（非代码偷工，是给用户的解释）：
  - 在 JSX text node / i18n value / toast / dialog message 内
  - 描述第三方系统（Chrome、OS、第三方 API）的暂时性限制或重试场景
  - 例：`<p>Chrome 重启了后台 worker，加密的 API key 暂时不能访问</p>`
- 函数 / 变量名含 `workaround` 但同时有具体上下文说明（如 `chromeRestartWorkaround` + 函数 docstring 解释原因）
- README / docs 描述历史决策（含 `Initially we used X but...`）

**reviewer 检查方法**：
- grep 关键词在代码注释 / PRD / 任务描述
- 对比 `package.json` 版本 vs `design.md` 标的版本
- 对比实现 vs PRD 的 AC 列表
- **判断时**：
  - 上下文有 why + 外部引用 + 在 user-facing 文案 → 例外不算违规
  - 上下文只有"暂时这样"无原因 → R3 违规
  - 在内部 PRD/设计文档"先做一半" → 必为 R3 违规（无例外）

**违规处置**：该维度（通常是"完整性"）自动 ≤ 3 分 + `R3-XXX`

---

## R4：禁过时技术

**触发样例**：
- 包版本不符合 design.md（如 design 标 React 18 但 package.json 是 React 17）
- 用了 deprecated API（如 React 旧 lifecycle）
- 用了项目里已废弃的内部模块（如 `legacy/` 目录的代码）

**例外**：
- 显式标为 v1 兼容期的代码（`/* @legacy-v1-compat */`）

**reviewer 检查方法**：
- 比对 design.md 标的版本 vs 实际版本
- 用 WebFetch 或本地知识检查是否 deprecated（context7 不可用时降级）

**违规处置**：该维度（通常是"一致性"）自动 ≤ 3 分 + `R4-XXX`

---

## R5：OSS 复用优先

> **判定归属：GAN 语义**（需判是否真有成熟 OSS + 成本对比矩阵 + 是否业务核心，靠 LLM 语义裁量，保留在 GAN reviewer）

**触发样例**：
- 自研功能 X，但 X 是常见需求且有成熟 OSS（autodev 强约束："必须 last-30-days WebSearch 扫"）
- 没有 OSS 扫描记录就开始写
- 重新发明轮子（自己写 date formatter / state machine / cache 等）

**例外**：
- 真的没有 OSS 满足需求（必须给出 OSS 比较矩阵证明）
- 自研的成本 < 集成 OSS 的成本（必须给数字）
- 业务核心代码（项目特定的核心模块）

**autodev 原话**：
> "Mandates OSS scanning documentation, comparison matrices for alternatives, explicit self-development justifications, and verification of last-30-days package data."

**reviewer 检查方法**：
- 看 `iteration-vault/04-architecture-and-api.md` 是否有 OSS 比较矩阵
- 看任务描述是否引用了 OSS 候选

**违规处置**：该维度（通常是"代码质量"）自动 ≤ 3 分 + `R5-XXX`

---

## R6：前端 icon 系统

> **判定归属：L3 硬判**（grep JSX text 节点 emoji Unicode + 检查 package.json icon 库 → Phase 10 L3 exit code 确定性阻塞；GAN reviewer 不再概率审本条）

**触发样例**：
- JSX text 节点直接用 emoji 作图标（如 `<span>🔥 推荐</span>`）
- 没集成 `lucide-react` / `@heroicons/react` / `phosphor-icons` 之一就开始写 UI
- 用图片当 icon 而非 icon component

**例外**：
- i18n JSON 值里允许（如 `"label": "🎉 庆祝"`）
- 代码注释里允许
- UGC 数据变量允许（如 user.avatar_emoji）
- README / 文档允许

**reviewer 检查方法**：
- grep JSX text 节点的 emoji（Unicode 检测）
- 检查 package.json 是否有 icon 库

**违规处置**：该维度（通常是"视觉规范"或"代码质量"）自动 ≤ 3 分 + `R6-XXX`

---

## R7：禁未验证环境断言

> **判定归属：L3 硬判**（grep 环境陈述 + 校验对应 `*-version` 输出 / env-capabilities.yaml 存在性 → Phase 10 L3 exit code 确定性阻塞；GAN reviewer 不再概率审本条）

**触发样例**：
- 任务/PRD 中说"环境没装 Node / pnpm / Docker"但没有 `node --version` 等真实输出证据
- 缺 `env-capabilities.yaml` 文件却说"环境受限"
- 假设某工具/服务存在但没验证

**autodev 原话**：
> "Any statement like 'environment lacks Node/pnpm/Docker' must include actual command output. Requires env-capabilities.yaml production documenting dependency status before proceeding."

**reviewer 检查方法**：
- grep PRD / 架构 / 任务文档里的"环境"陈述
- 看是否有对应的 `*-version` 输出 / env-capabilities.yaml

**违规处置**：该维度（通常是"完整性"）自动 ≤ 3 分 + `R7-XXX`

---

## 项目专属 redlines（可选扩展，按项目业务自定义）

> 通用 7 红线（R1-R7）适用所有项目。如项目有特定业务约束，可加 R8/R9... 等。下面是 **项目的示例**（universal 版**不强制**这些，仅做扩展示范）：

### 示例 R8（项目示例）：LLM 输出 API 三字段缺失

**触发样例**：
- LLM 输出类 API 响应缺 `confidence` 字段
- 高风险决策 API 缺 `human_review_required` 字段
- 数据查询 API 缺 `data_source` 字段

**违规处置**：对应维度 ≤ 3 分 + `R8-XXX`

### 示例 R9（项目示例）：自定义协议违规

**触发样例**：
- 项目要求特定 RPC 协议（如 项目协议）但用 REST
- 消息缺业务定的信封字段

**违规处置**：对应维度 ≤ 3 分 + `R9-XXX`

### 如何为你的项目加新红线

1. 在 `constitution.md` 项目铁律段 / `steering/` 相应域文件定义项目专属业务约束
2. 在本文件追加 R8/R9/... 段，写明触发样例
3. 更新 §reviewer 检查输出格式，加新行
4. 更新 §与 4 维打分的联动表

---

## reviewer 检查时的输出格式

reviewer 在 `<output>/round-N/scorecard.md` 里必须含：

```markdown
## Quality Redlines 检查

| Redline | 状态 | 违规清单 |
|---|---|---|
| R1 占位符 | ✅ | 无 |
| R2 mock | ❌ | R2-001: src/api/users.ts:42 用 `fakeUserData` |
| R3 降级语言 | ⚠️ | R3-001: PRD 中含"先用简化版" |
| R4 过时技术 | ✅ | 无 |
| R5 OSS 复用 | ✅ | 无（已查 OSS） |
| R6 emoji icon | ✅ | 无 |
| R7 未验证环境 | ✅ | 无 |
| R8 项目专属（如适用）| ✅ / - | 项目自定 |
| R9 项目专属（如适用）| ✅ / - | 项目自定 |

**critical redlines hit**: R2-001
→ 该轮 verdict: FAIL
```

---

## 与 4 维打分的联动

| Redline | 默认影响哪个维度 |
|---|---|
| R1 占位符 | 完整性 |
| R2 mock | 鲁棒性 或 完整性 |
| R3 降级语言 | 完整性 |
| R4 过时技术 | 一致性 |
| R5 OSS 复用 | 代码质量 |
| R6 emoji icon | 视觉规范 或 代码质量 |
| R7 未验证环境 | 完整性 |
| R8 项目专属 | 按业务定义自动选维度 |
| R9 项目专属 | 按业务定义自动选维度 |

reviewer 自由判定影响哪维（可不只一维），但**只要触发任一 redline，对应维度强制 ≤ 3 分**。

---

## 维护备忘

- autodev 更新 quality-redlines 时同步本文件
- 项目新发现的反模式作为新红线追加（R10 R11 ...）
- 每次迭代 reviewer 误报某 redline，调整 reviewer prompt 的判定阈值
