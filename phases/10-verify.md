# 🛡️ 上线前质量检查

> 内部编号：Phase 10  |  独立命令：/u-verify [--quick | --layer contract|static|arch|runtime]
> 模式：🤖 Autonomous + 六层验收 + 红线编号 + 失败自动回退（v4 重写，学 autodev-verify；v6 插入 L3.5）
> 六层：L1 契约 / L2 红线 / L3 静态 / L3.5 架构门禁 / L4 运行时 / L5 acceptance

## 这是什么

正式发布前的**最后一道技术关**。autodev 实证设计的分层独立验收 + 红线编号 + 失败自动回退上一 Step，v6 起共 6 层：

| 层 | 内容 | 失败处理 |
|---|---|---|
| **L1 契约** | `feature-ledger.json` 全绿前提 + **逐条重放 evidence**（不信 status 字段）+ 读 `06-task-breakdown.md` 任务，对照 `acceptance_criteria` 逐条验 | 任意条 ❌ / 缺证据 → 回 Phase 6 或 7 |
| **L2 红线** | 7 Quality Redlines（学 autodev）+ 项目专属红线 R8/R9（如有）| 任意红线触发 → 回 Phase 7 修代码 |
| **L3 静态** | tsc + lint + 类型检查 + 单测 + 依赖审计 | 失败 → 回 Phase 7 修 |
| **L3.5 架构门禁**（v6 新增） | dependency-cruiser 确定性扫描：循环依赖 / 模块边界违规 / 孤儿模块 / 生产代码依赖 devDependencies（规则来自 ADR 翻译）| exit 非零 → 回 Phase 7 修（非 JS/TS 项目：跳过并记录）|
| **L4 运行时** | 真发 API 请求 + Playwright 测页面 + 旅程连续性 | 失败 → 回 Phase 7 修 |
| **L5 acceptance** | 调外部 `acceptance-testing` skill 跑 E2E | 失败 → 回 Phase 7 |

**v2/v3 → v4 变化**：
- ❌ v2/v3：5 层"糊"，无编号 + 无自动回退
- ✅ v4：每层独立 + **红线编号系统**（如 `R3-001: placeholder in src/foo.ts:42`） + **失败自动回退上一 Step**

**v5 → v6 变化**：
- ✅ 插入 **L3.5 确定性架构门禁**：LLM 审查会"看走眼"，dependency-cruiser 是确定性工具——ADR 里的架构决策翻译成 `.dependency-cruiser.cjs` 规则后，违规就是 exit 非零，没有商量余地
- ✅ L1 契约层新增 **feature-ledger.json 全绿前提**：账本里还有 `failing` 条目 = 验收不通过，无论测试跑没跑过（防"提前宣布完工"）

---

## 目标

输出**可追溯的违规清单** + 自动回退到对应修复 phase。**3 次重试仍挂触发 R3 红线**。

---

## 输入

- `iteration-vault/constitution.md` + `iteration-vault/steering/`（来自 Phase 5.9 压缩 — 含项目铁律 + 架构不变量）
- `iteration-vault/feature-ledger.json`（来自 Phase 6 双写 — L1 全绿前提）
- `iteration-vault/06-task-breakdown.md`（含 acceptance_criteria）
- `iteration-vault/02-PRD.md` 的 AC
- `iteration-vault/04-api-spec.yaml`（contract test 用）
- `iteration-vault/04-architecture-and-api.md` 的契约定义
- `iteration-vault/09-review-reports/summary.md`（确保 must-fix 已修）
- 项目根 `.dependency-cruiser.cjs`（来自 Phase 3 ADR 翻译 — L3.5 用，详见 `integrations/dependency-cruiser.md`）
- `integrations/test-planner.md`（测试策略层）
- `principles/karpathy-llm-coding.md`
- `gan-engine/quality-redlines.md`
- `templates/verification-redlines-numbered.md`

---

## 工作流（6 层独立执行）

### Step 1：L1 契约层

**调用**: `/autodev-verify --layer contract`

**前提检查（v6 新增，先于一切）**：读 `iteration-vault/feature-ledger.json`——**全部条目 `status: "passing"` 才有资格进入逐条验收**。还有任何 `failing` 条目 = L1 直接判 ❌（无论测试跑没跑过），违规编号 `L1-LEDGER-XXX` 指向对应条目 id。账本条目在 Phase 6 建立后禁止删除/改描述，所以"删掉没做完的条目假装全绿"这条路不存在。

**可重放证据校验（v6 整改新增，比 `status` 字段更硬）**：L1 **不信任 `status: "passing"` 这个自报字段**，改为逐条**校验 evidence 可重放**——每条标 `passing` 的 AC 必须附 `evidence` 字段（通过的测试 id / 真实 API 响应快照路径 / Playwright 断言 id），且本层要**实际重放**：
- evidence 是测试 id → **重跑该测试**，绿才算数
- evidence 是 API 响应快照路径 → **重放该快照请求**并比对响应 schema
- evidence 是 Playwright 断言 id → 对应断言在 L4 重跑时须通过
- **无 `evidence` 字段的 AC 一律不算通过**（哪怕 status 写着 passing）——判 ❌，违规编号 `L1-EVIDENCE-XXX` 指向条目 id，回 Phase 7 补做+补证据（不是改 status 字段）。理由：整改把"同源 GAN 自己判自己过就改账本"的闭环换成客观可重放证据，status 字段可被 AI 乐观误标，重放跑不通就是没通。

**检查项**：
- `feature-ledger.json` 全绿（前提，见上）
- 每条 `passing` AC 的 `evidence` **可重放**（重跑测试 / 重放 API 快照 / Playwright 断言，见上）——无 evidence 或重放失败即不算通过
- 每个 `06-task-breakdown.md` 任务的 `acceptance_criteria` 逐条
- API 入参出参符合 `04-api-spec.yaml`
- DB schema 与实际 migration 一致

**输出**: 违规清单（含 `L1-XXX` 编号；无证据的判 `L1-EVIDENCE-XXX`）

**失败处理**: 任意条 ❌ → 回 Phase 6 重订任务（不是回 7 修代码 — L1 是任务定义层）；若是 ledger 有 `failing` 条目、或某 AC 缺 evidence / 重放跑不通 → 回 Phase 7 把对应任务真正做完并补上可重放证据（验证通过才许标 passing）

### Step 2：L2 红线层

**调用**: 跑 `gan-engine/quality-redlines.md` 全部红线扫描 + 比对 constitution.md（+ 命中的 steering/ 分域文件）

**红线定义和 grep 命令唯一来源**：`gan-engine/quality-redlines.md` §reviewer 检查方法。
本文件不复述（SSOT 约定）。要改红线只改 quality-redlines.md。

**输出**：每条违规带编号写到 `iteration-vault/10-verification-redlines.md`：
- 格式：`L2-R<X>-<NNN>: <file>:<line>: <详情>`
- 编号体系模板：见 `templates/verification-redlines-numbered.md`

**任何 FAIL → 同时写 DEBUG-TRACE.md E[NNN]** 一条记录（含触发检测器 / 命中位置 / 关联红线编号 / 当前重试次数 / 自动行动）。

**失败处理**: 任意 critical（R1/R2/R3 必为 critical）→ 回 ⌨️ 代码实施（Phase 7）修代码

### Step 3：L3 静态层

**调用**: `/autodev-verify --layer static`

**检查项**：
- TypeScript `tsc --noEmit` 0 错误
- ESLint 0 错误
- 单元测试 `npm test` 通过
- 依赖审计 `npm audit` 无 high/critical 漏洞
- 类型检查覆盖率 ≥ 95%

**失败处理**: 任意失败 → 回 Phase 7 修

### Step 3.5：L3.5 确定性架构门禁（v6 新增）

**为什么单独一层**：L2/L9 审查靠 LLM 判断，会漏；架构约束（模块边界）是 ADR 白纸黑字定过的，应该用**确定性工具**硬卡——命中就是命中，exit code 说话。

**唯一确定性判定点（v6 整改·对接 Phase 4 去重）**：架构边界违规 / 循环依赖 / schema 边界这类**有硬规则**的检查，**唯一确定性判定点就是本层 L3.5 dependency-cruiser**。Phase 4 大架构 GAN 已把这些硬规则检查剥出（只留选型合理性/隐性耦合这类概率判断），不再概率审一遍边界；本层承接为唯一确定性裁决。避免"Phase 4 GAN 概率审一遍、L3.5 又确定性跑一遍"的重复 + 顺序颠倒。

**调用**: `npx depcruise --config .dependency-cruiser.cjs src`（详细操作见 `integrations/dependency-cruiser.md`）

**检查项**（4 项标配 + ADR 翻译规则）：
- 循环依赖（A→B→A）
- 模块边界违规（ADR 决策翻译成的 forbidden 规则，如"UI 层不得直接访问数据层"）
- 孤儿模块（没人引用的死文件）
- 生产代码依赖 devDependencies

**规则文件来源**：`.dependency-cruiser.cjs` 由 Phase 3 ADR 产出时标注的"可翻译决策"生成（翻译对照表见 `integrations/dependency-cruiser.md`）。规则文件不存在 → 本层首跑时按 ADR 现场生成再跑。

**判定**：**exit code 非零 = 门禁失败**，与其他层同权计入 R3 的 3 次重试。

**输出**: 违规清单（含 `L3.5-XXX` 编号，每条带命中的规则名 + from/to 路径）

**失败处理**:
- 代码真违规 → 回 Phase 7 修代码
- 规则本身错译（与 ADR 原意不符）→ 对照 ADR 修 `.dependency-cruiser.cjs`，在验收报告里记一笔，重跑本层

**降级路径**：非 JS/TS 项目（dependency-cruiser 不适用）→ 本层**跳过并记录**（报告里写 `L3.5: SKIPPED（非 JS/TS 项目）`），不算失败；JS/TS 项目但 Node < 22 或未装 → 先按 `integrations/dependency-cruiser.md` 装成 devDependency，装不上才降级跳过并记录原因。

### Step 4：L4 运行时层

**调用**: `/autodev-verify --layer runtime`

**检查项**：
- API 真发请求（用 Postman collection from Phase 4 §2 API 整理）+ 响应 schema 校验
- Playwright 测每个新 UI 页面：能 render + 关键交互能点 + 状态切换正确（loading/empty/error/success 三态实际渲染）
- 用户旅程连续性测：从 05a 用户旅程图自动跑，确保跳转无 404 / 死链
- 数据库 transaction 完整性测

**失败处理**: 任意失败 → 回 Phase 7 修

### Step 5：L5 acceptance（E2E）

**调用**: `acceptance-testing` skill（外部）

**检查项**：
- PRD AC 逐条跑（自动化能跑的）
- 关键用户故事 E2E 跑通

**失败处理**: 失败 → 回 Phase 7 修

---

## 红线编号系统

所有违规带编号，写到 `iteration-vault/10-verification-redlines.md`（按 `templates/verification-redlines-numbered.md`）：

```
L1-001: 任务 #5 acceptance_criteria 第 3 条未满足
L1-002: API /users/:id 返回 schema 缺 confidence 字段（PRD §7.3 要求）

L2-R1-001: src/api/orders/cancel.ts:42 含 `// TODO: handle edge case`
L2-R2-001: src/lib/llm/pricing.ts:18 用 `mockLLMResponse`
L2-R8-001: GET /api/v1/llm/pricing 返回缺 confidence 字段

L3-001: src/components/OrderTable.tsx:34 TypeScript 类型错（implicit any）
L3-002: ESLint no-unused-vars 在 src/api/users.ts:12

L3.5-001: [no-circular] src/services/order.ts → src/services/inventory.ts → src/services/order.ts
L3.5-002: [adr-003-ui-not-to-data] src/ui/OrderPage.tsx → src/data/orderRepo.ts（ADR-003: UI 层不得直接访问数据层）

L4-001: GET /api/v1/orders 返回 500（reproducible）
L4-002: /orders 页面 loading 状态未实现（应有 spinner）

L5-001: PRD AC #4 "下单后立即扣库存" — 集成测试失败
```

每个编号关联 `constitution.md` 铁律第 N 条（如 `R3-001` 关联 R3 降级语言）→ 可追溯；`L3.5-XXX` 关联 `.dependency-cruiser.cjs` 规则名 → 追溯到源头 ADR。

---

## Quick mode（v4 新增）

中间 phase（Phase 5 §2 UI Spec / 6 / 7 间隔）可用 quick mode 只跑 L1-L3.5（轻量——L3.5 是确定性工具，秒级，quick 也带上），Phase 10 跑 L1-L5（全量）。

```
/autodev-verify --quick           # L1-L3.5 only
/autodev-verify                   # 默认 L1-L5
/autodev-verify --layer contract  # 单层
```

---

## 失败回退（v4 自动化）

| 层失败 | 自动回退到 |
|---|---|
| L1 | Phase 6 重订任务（`06-task-breakdown.md`）；ledger 有 failing 条目 → Phase 7 做完对应任务 |
| L2 (R1/R2/R3 critical) | Phase 7 修代码 |
| L2 (R4-R9) | Phase 7 修代码 |
| L3 | Phase 7 修代码 |
| L3.5 | Phase 7 修代码（规则错译时对照 ADR 修 `.dependency-cruiser.cjs` 后重跑本层）|
| L4 | Phase 7 修代码 |
| L5 | Phase 7 修代码 + 可能 Phase 4 调架构 |

**自动重跑**：修完后 skill 自动重跑 Phase 10。最多 3 次重试。

---

## R3 红线触发条件

3 次重试仍未通过任一层 → 触发 R3 红线 → 暂停 + 写 `ESCALATION-R3.md` + 升级 PM。

PM 决策：
- 缩范围 → 删除导致失败的任务 → 跑 L1-L5（注意：缩范围须由 PM 在 Phase 6 层面删任务 + 同步删 feature-ledger 对应条目——这是唯一允许删账本条目的场景，须在复盘记录里留痕）
- 改方案 → 回 Phase 4 调架构
- 推迟 → 归档 vault，下次重新跑

---

## 产出

- `iteration-vault/10-verification-report.md`（6 层总结）
- `iteration-vault/10-verification-redlines.md`（违规清单 + 编号）
- `iteration-vault/10-baseline-screenshots/`（L4 Playwright 截图）
- 各层 raw 日志（`10-l1.log`、`10-l3.5.log` 等）

---

## 对 PM 的摘要

```
Phase 10 六层验收完成（第 [N] 次跑）:
- L1 契约: ✅ / ❌ [X 项违规]（feature-ledger: [X/X] 绿）
- L2 红线: ✅ / ❌ [X 项 critical / Y 项 major]
- L3 静态: ✅ / ❌
- L3.5 架构门禁: ✅ / ❌ [X 项违规] / ⏭️ SKIPPED（非 JS/TS）
- L4 运行时: ✅ / ❌
- L5 acceptance: ✅ / ❌
总判: [PASS / FAIL]

如 FAIL，违规清单见 iteration-vault/10-verification-redlines.md
自动回退到 Phase [X] 修复中...
```

---

## 与其他 phase 的接口

**上游**：所有 Phase 2-9 输出；特别地——
- Phase 3 ADR 里标注的"可翻译决策"→ L3.5 的 `.dependency-cruiser.cjs` 规则来源
- Phase 4 从大架构 GAN **剥出的边界/循环依赖/schema 硬规则检查** → 由本层 L3.5 承接为唯一确定性判定点（Phase 4 GAN 不再概率审这些）
- Phase 6 双写的 `feature-ledger.json` → L1 全绿前提 + **每条 passing AC 附可重放 evidence**（Phase 7 每任务完成即更新，无证据不许标 passing）

**下游**：
- L5 PASS → 流程继续到 Phase 11 发布说明（v5 已删除原 Phase 10.5，真人验收角色由 ⛳ 早晨复盘覆盖）
- 任意层 FAIL + 3 次重试不过 → R3 红线 → PM

---

## Standalone 模式

可独立触发：`/u-verify [--quick | --layer contract|static|arch|runtime]`

```
/u-verify                       # 默认 L1-L5 全跑
/u-verify --quick               # 仅 L1-L3.5（轻量，开发中用）
/u-verify --layer contract      # 仅 L1 契约层
/u-verify --layer static        # 仅 L3 静态层
/u-verify --layer arch          # 仅 L3.5 架构门禁层
/u-verify --layer runtime       # 仅 L4 运行时层
```

不依赖主流水线 / iteration-vault，直接对当前工作目录 + 当前 git HEAD 跑六层验收。

输入解析：
- 没有 iteration-vault/ → 降级跑（L1 跳过，L2-L5 照跑；L3.5 有 `.dependency-cruiser.cjs` 就跑，没有则只跑 4 项标配规则）
- 有 iteration-vault/ → 全套跑

输出：
- 单跑模式：`.u-verify-report-<timestamp>.md` 到当前目录
- 流水线模式：`iteration-vault/10-verification-report.md`

任何 FAIL → 同时写 DEBUG-TRACE.md 一条 E[NNN] 记录。

---

## 维护备忘

- 红线编号格式（`L1-XXX` / `L2-RY-XXX` / `L3.5-XXX`）跨迭代稳定，PM 历史追溯
- Quick mode 在 Phase 5/6/7 间用，加快开发循环
- L4 runtime 测试 mocking 与不 mocking 的平衡（autodev 实证：能不 mock 就不 mock）
- L5 acceptance-testing 外部 skill 升级时同步本文件
- L3.5 依赖 dependency-cruiser（v18，Node 22+，按项目 devDependency 锁版本）；ADR 变更时记得同步 `.dependency-cruiser.cjs`（详见 `integrations/dependency-cruiser.md`）
