# dependency-cruiser 确定性架构门禁

> **来源**：dependency-cruiser（sverweij/dependency-cruiser，MIT，v18，需 Node 22+）。2026-07-05 核验。
> **用法**：Phase 3 ADR 产出后把"可翻译决策"生成 `.dependency-cruiser.cjs`；Phase 10 L3.5 用它跑确定性架构扫描，exit code 非零 = 门禁失败。
> **定位**：LLM 审查（GAN / L2 红线）靠判断，会漏；架构边界是 ADR 白纸黑字定过的约束，用确定性工具硬卡——命中就是命中，没有商量余地。两者互补，不互相替代。

---

## 这是什么

一个 JS/TS 生态的**依赖关系规则引擎**：你用规则文件声明"什么依赖是被禁止的"，它扫描整个 import 图，违规即报错。对本 skill 而言它干 4 件标配事 + N 件 ADR 定制事：

| 检查项 | 对应规则 | 抓什么 |
|---|---|---|
| 循环依赖 | `no-circular` | A→B→A（耦合债的头号来源，tech-debt 9 维度的维度 9）|
| 模块边界违规 | ADR 翻译规则（见下）| "UI 不得直接访问数据层"这类 ADR 决策被代码违反 |
| 孤儿模块 | `no-orphans` | 没人引用的死文件（往往是重构残留）|
| 生产依赖 devDeps | `not-to-dev-dep` | `src/` 里 import 了 devDependencies（上线即炸）|

**适用范围**：仅 JS/TS 项目（含 monorepo）。非 JS/TS 项目 → L3.5 降级为"跳过并记录"，见文末降级路径。

---

## 安装与初始化

**按项目安装为 devDependency**（不装全局——版本随项目锁定，团队/CI 一致）：

```bash
# 前置：Node 22+（node --version 确认；不满足见降级路径）
npm install --save-dev dependency-cruiser

# 可选：交互式生成初始配置（本 skill 通常直接按下文模板写，不依赖 init）
npx depcruise --init
```

**运行**（Phase 10 L3.5 的标准调用）：

```bash
npx depcruise --config .dependency-cruiser.cjs src
```

- 命中 `severity: 'error'` 规则 → **exit code 非零** → L3.5 判 FAIL，计入 R3 的 3 次重试
- 命中 `severity: 'warn'` → 报告记录，不阻塞
- 输出逐条写入 `iteration-vault/10-verification-redlines.md`，编号 `L3.5-XXX`，带规则名 + from/to 路径

---

## ADR 决策 → 规则翻译对照表

Phase 3 产出 ADR 时，凡属"模块间依赖约束"类的决策都标注为**可翻译决策**，按下表翻译进 `.dependency-cruiser.cjs`：

| ADR 决策类型 | ADR 原文示例 | 翻译成的规则 |
|---|---|---|
| 分层禁越权 | "UI 层不得直接访问数据层，必须经 service 层" | `forbidden: from ^src/ui → to ^src/data` |
| 单向依赖 | "domain 层不依赖 infra 层（依赖倒置）" | `forbidden: from ^src/domain → to ^src/infra` |
| 模块封装 | "orders 模块只能通过其 index.ts 被外部引用" | `forbidden: from 模块外 → to ^src/orders/(?!index)` |
| 统一出入口 | "禁止直接 import axios，必须走统一 http client" | `forbidden: from 非 client 路径 → to node_modules/axios` |
| 禁跨端引用 | "server 代码不得 import 浏览器端模块" | `forbidden: from ^src/server → to ^src/client` |

**不可翻译的 ADR**（如"选 PostgreSQL 而非 MongoDB"、命名规范、性能预算）不进规则文件——那些归 L2 红线 / constitution.md 管。

### 规则文件完整示例

```js
/** .dependency-cruiser.cjs — 4 项标配 + ADR 翻译规则（按 ADR 编号命名，可追溯）*/
module.exports = {
  forbidden: [
    // ── 标配四件套 ──
    {
      name: 'no-circular',
      severity: 'error',
      comment: '循环依赖（A→B→A）',
      from: {},
      to: { circular: true },
    },
    {
      name: 'no-orphans',
      severity: 'warn',   // 孤儿默认 warn：可能是刚建还没接线的文件
      comment: '孤儿模块（没人引用的死文件）',
      from: {
        orphan: true,
        pathNot: ['\\.d\\.ts$', '(^|/)\\.[^/]+', '(^|/)[^/]+\\.config\\.(js|cjs|mjs|ts)$'],
      },
      to: {},
    },
    {
      name: 'not-to-dev-dep',
      severity: 'error',
      comment: '生产代码不得依赖 devDependencies',
      from: { path: '^src' },
      to: { dependencyTypes: ['npm-dev'] },
    },
    {
      name: 'not-to-unresolvable',
      severity: 'error',
      comment: 'import 了解析不到的模块（拼错路径/漏装依赖）',
      from: {},
      to: { couldNotResolve: true },
    },
    // ── ADR 翻译示例（规则名带 ADR 编号 → L3.5-XXX 违规可追溯到源头决策）──
    {
      name: 'adr-003-ui-not-to-data',
      severity: 'error',
      comment: 'ADR-003: UI 层不得直接访问数据层，必须经 service 层',
      from: { path: '^src/ui' },
      to: { path: '^src/data' },
    },
    {
      name: 'adr-005-domain-not-to-infra',
      severity: 'error',
      comment: 'ADR-005: domain 层不依赖 infra 层（依赖倒置）',
      from: { path: '^src/domain' },
      to: { path: '^src/infra' },
    },
  ],
  options: {
    doNotFollow: { path: 'node_modules' },
    tsPreCompilationDeps: true, // TS 项目：按编译前 import 分析（含 type-only import）
    tsConfig: { fileName: 'tsconfig.json' },
  },
};
```

---

## 与其他 phase 的接口

| 接口点 | 谁 | 干什么 |
|---|---|---|
| **Phase 3（📐 技术方案 + ADR）** | ADR 产出时 | 把"模块间依赖约束"类决策**标注为可翻译决策**（adr-skill 产出里加一行标记），供本文件对照表翻译 |
| **Phase 10 L3.5（🛡️ 上线前质量检查）** | 验收时 | 规则文件不存在 → 按 ADR 现场生成再跑；存在 → 直接 `npx depcruise --config .dependency-cruiser.cjs src`；exit 非零 = FAIL → 回 Phase 7 修代码，计入 R3 重试 |
| **ADR 变更时** | 任何迭代 | 同步更新 `.dependency-cruiser.cjs` 对应规则（规则名带 ADR 编号，改哪条一目了然）；规则错译（与 ADR 原意不符）→ 修规则不修代码，验收报告记一笔 |

**规则文件归属**：`.dependency-cruiser.cjs` 放**项目根**（不是 iteration-vault）——它是系统级持久约束，跨迭代生效，随代码进版本库。

---

## 降级路径（若不可用）

| 情况 | 处理 |
|---|---|
| 非 JS/TS 项目 | L3.5 **跳过并记录**（报告写 `L3.5: SKIPPED（非 JS/TS 项目）`），不算失败；架构边界约束退回 L2 红线 + GAN 审查靠 LLM 把关 |
| Node < 22 | 先建议升级；不能升 → 跳过并记录原因（同上一行） |
| npm install 失败（网络/权限） | 重试 1 次；仍失败 → 跳过并记录，写入残留项待下次迭代补 |
| 项目无 `src/` 目录约定 | 扫描目标按实际源码目录调整（如 `app/` `lib/` `packages/*/src`），写进规则文件的调用注释 |

---

## 相关但不配套：eslint-plugin-boundaries

`eslint-plugin-boundaries` 是**独立的第三方项目**（javierbrea 维护），不是 dependency-cruiser 的配套件。它在 ESLint 层做类似的边界约束（元素类型 + 允许矩阵），优势是**编辑器里实时红线**（写的时候就报），劣势是不做循环依赖全图分析。

**本 skill 的取舍**：L3.5 门禁只认 dependency-cruiser（一个真相源，exit code 判定干净）；项目若想加 eslint-plugin-boundaries 做编辑期提前反馈，是锦上添花的互补项，**两套规则须人工保持一致**（skill 不自动同步）。

---

## 维护备忘

- 版本锁在项目 package.json（devDependency），升级前看 changelog——规则 schema 偶有变化
- `no-orphans` 的 `pathNot` 排除清单按项目实际调整（config 文件 / 类型声明 / 脚本目录），别让误报淹没真孤儿
- monorepo：每个 workspace 可各放一份规则文件，或根级一份 + `--config` 指定；扫描路径对应调整
