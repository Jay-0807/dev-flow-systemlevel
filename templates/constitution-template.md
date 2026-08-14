# constitution.md 模板（< 60 行硬上限）

> Phase 5.9 文档压缩自动生成 / 修订 `iteration-vault/constitution.md` 按本模板。
> 学 spec-kit `.specify/memory/constitution.md`：**版本化治理文件**——首次迭代生成 v1.0，后续迭代继承修订、不从零重写；改必升版本号 + 写原因。
> 与 steering/ 的分工：本文件放**跨迭代不变的铁律**；技术栈 / 命名等领域约束放 steering/（见 `templates/steering-templates.md`）；迭代级特殊约束放 INDEX.md「本次迭代特殊点」。

---

```markdown
# Project Constitution（项目宪法）

> **版本**: v<X.Y>  |  **修订日期**: <YYYY-MM-DD>  |  **修订原因**: <一句话；首版写"首次生成">
> 本文件是项目治理真相源。**所有 Phase 6/7/8/9/10 的 agent prompt 必须引用本文件。**
> 修订纪律：只允许升版本号 + 记原因的显式修订，禁止静默改动；违反本文件任一条 → reviewer 直接 FAIL。

---

## 修订历史（只追加不删除）

| 版本 | 日期 | 修订原因 |
|---|---|---|
| v1.0 | <YYYY-MM-DD> | 首次生成 |

---

## 1. Karpathy 编码 5 条（全项目全 phase 生效，详见 principles/karpathy-llm-coding.md）

1. **Think Before Coding** — 动手前显式列假设，模糊必问不默推
2. **Simplicity First** — 最少代码解决问题，写前过懒惰梯 7 层
3. **Surgical Changes** — 只改任务必需，不顺手优化无关代码
4. **Goal-Driven Execution** — 给可验证成功标准，循环迭代到达成
5. **修根因不修症状** — bug 在共享根因处修一次，不逐调用点打补丁

---

## 2. 项目铁律（≤ 8 条）

- **7 Quality Redlines 全部生效**：R1 占位符 / R2 mock 替代 / R3 降级语言 / R4 过时技术 / R5 OSS 优先 / R6 emoji UI icon / R7 未验证环境断言（详见 gan-engine/quality-redlines.md）
- ❌ 直接删 API 接口（必须 deprecate → 过渡期 → 真删）
- ❌ 业务规则硬编码进代码
- ❌ 测试挂了改测试凑通过（goal 是 functionality work）
- <项目合规要求，如：LLM API 元数据三字段 confidence / human_review_required / data_source（仅 AI 原生项目）>
- <按项目实际追加，跨迭代不变的才进这里>

---

## 3. 架构不变量（≤ 8 条；可翻译成 dependency-cruiser 规则的条目标 ⚙️，供 Phase 10 L3.5 确定性门禁）

- ⚙️ <例：UI 层不得直接访问数据层（forbidden: from ui to data）>
- ⚙️ <例：跨模块只经 public API，禁 deep import>
- ⚙️ <例：生产代码不得依赖 devDependencies>
- <例：跨业务边界不共享 DB 表>
- <例：服务间通信信封字段强制（如项目有自定协议）>
- <从 04-architecture-and-api.md + ADR 提取；openspec/specs/ 存在时须与其一致>

---

**生成器**: Phase 5.9 compress
**本文件行数**: <X> / 60
```
