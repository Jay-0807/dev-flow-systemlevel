# steering/ 分域模板（三合一：product / tech / structure，每文件 < 40 行硬上限）

> Phase 5.9 文档压缩自动生成 `iteration-vault/steering/` 按本模板。学 Kiro steering：**分域拆分 + 头部标注加载条件**。
> 与 constitution.md 的分工：constitution 放跨迭代铁律（版本化，改动有仪式）；steering 放**领域约束**（随技术栈 / 结构演进直接更新，无版本仪式）。
> **加载条件语义**：`always` = 所有 Phase 6+ agent prompt 必带；`fileMatch: <glob>` = 仅当 task 涉及匹配路径时带上（Phase 7 spawn task agent 时判定）。
> ⚠️ 内置 3 类（product / tech / structure）每次必生成；security / testing 仅在命中风险面时追加（见 §4）。

---

## 1. steering/product.md（产品域）

```markdown
---
加载条件: always
---
# Steering · Product

## 目标用户与核心用例（≤ 5 条）
- <用户画像一句话>：<核心用例>（详见 01.5-user-research.md §2）

## 业务规则位置（指针，不内联）
- <规则域>：02-PRD.md §5 / 04-architecture-and-api.md §2 / business_rule 表

## 明确不做什么（本项目边界）
- ❌ <PRD Non-Goals 提取>
- ❌ <例：不做多租户，单团队部署>
```

---

## 2. steering/tech.md（技术域）

```markdown
---
加载条件: always
---
# Steering · Tech

## 技术栈版本（启动时检测填入）
- 语言 / 框架 / ORM / 数据库 / 样式方案: <名称+版本，逐行>

## 命名约定
| 类型 | 规则 | 例子 |
|---|---|---|
| 文件 | kebab-case | `user-orders.tsx` |
| 组件 | PascalCase | `UserOrders` |
| 函数 | camelCase | `getUserOrders` |
| DB 表/字段 | snake_case | `user_orders` |
| API 路径 | snake_case + 复数 | `/api/v1/user_orders` |

## API 鉴权 / 响应标准
- 用户→后端: Bearer JWT；错误格式: RFC 9457 + `code` 业务码
- 幂等: POST 必支持 `Idempotency-Key`；限流: <per-user/min>

## 技术栈禁用模式
- ❌ 同资源混用 REST + GraphQL + RPC 两条路径
- ❌ POST 用作 GET；❌ 版本写在 query/cookie/header 三处不统一
```

---

## 3. steering/structure.md（结构域）

```markdown
---
加载条件: always
---
# Steering · Structure

## 目录结构（简版树，只到模块级）
<项目根>/
├── apps/web/        ← 前端
├── services/api/    ← 后端
└── packages/shared/ ← 共享类型

## 模块归属（新代码放哪里）
| 改动类型 | 去处 |
|---|---|
| 新 UI 页面 | apps/web/src/pages/ |
| 新 API endpoint | services/api/src/routes/ |
| 跨模块共享类型 | packages/shared/ |

## 嵌套 CLAUDE.md 索引（多模块项目，由 Phase 5.9 Step 5 生成）
- apps/web/CLAUDE.md / services/api/CLAUDE.md
- ⚠️ 事实纪律：Claude Code 不读 AGENTS.md，路径作用域约束只用嵌套 CLAUDE.md
```

---

## 4. 风险面追加文件：security.md / testing.md（命中才生成）

**触发判定**：需求命中风险面（💰 钱 / 🔐 认证 / ⚡ 并发 / 🗄️ 数据完整性 / 📜 合规，判定规则复用 `reference/risk-fast-lane.md` 的 RISK 检查）时，Phase 5.9 **必须追加生成**这两份；未命中不生成（Simplicity First，不做没要求的防御性文档）。

```markdown
---
加载条件: fileMatch: <风险面相关路径 glob，例 "services/api/src/auth/**"；拿不准就 always——安全约束宁多勿漏>
---
# Steering · Security

## 鉴权边界
- <哪些路径必须过鉴权 / 哪些角色能碰哪些资源，从 04 §2 提取>

## 敏感数据处理
- <PII / 支付凭据字段清单 + 脱敏/加密要求>

## 并发与幂等
- <钱与库存类操作的锁 / 事务 / 幂等键要求>

## OWASP LLM 要点（仅 AI 原生项目）
- 详见 integrations/owasp-llm-2025.md，本迭代命中项: <列编号>
```

```markdown
---
加载条件: fileMatch: <同 security.md 的 glob>
---
# Steering · Testing

## 风险面用例底线（缺任一 → Phase 10 L1 不过）
- <例：支付失败回滚 / 重复提交幂等 / 越权访问 403，逐条列>

## 覆盖要求
- 风险面模块单测覆盖 ≥ <N>%；关键路径必有集成测试

## 纪律
- ❌ 测试挂了改测试凑通过（constitution 铁律，此处重复是故意的）
```

---

## 维护备忘

- steering 文件由 Phase 5.9 每迭代复核更新；task agent 反馈"缺关键约束" → 收紧 fileMatch glob 或改 always
- 单文件逼近 40 行 → 砍例子保规则，内容降级为指回原文档的指针
