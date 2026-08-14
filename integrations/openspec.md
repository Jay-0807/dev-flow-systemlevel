# OpenSpec 集成 — 规格真相源（双轨制）

> **来源**：Fission-AI/OpenSpec（MIT）。CLI **1.5.0 已全局安装**（2026-07-05 核验）。
> **用法**：Phase 2 PRD 起草前读相关域 spec；Phase 4 把架构/API 变更写成 delta 提案 + validate；Phase 11.5 迭代收尾执行 archive；Phase 12.5 复盘确认 archive 已执行。
> **核心价值**：v6 之前，"系统现在是什么行为"散落在历次 iteration-vault 里，要回答"登录目前到底怎么工作"得考古 N 个迭代目录。OpenSpec 提供一个**按域组织、随每次变更合并更新**的持久规格库——回答"现状"看 specs/，回答"怎么变成这样的"看 vault。

---

## 双轨分工声明（PM 2026-07-05 拍板，显式声明）

| 轨道 | 记什么 | 组织方式 | 更新时机 |
|---|---|---|---|
| `iteration-vault/` | **流程史**：每次迭代怎么做的（PRD / ADR / GAN 痕迹 / 验收报告） | 按迭代组织（一次迭代一个目录） | 迭代过程中持续写入，收尾封存 |
| `openspec/specs/` | **系统当前行为**的真相源（现在是什么，不是曾经想做什么） | 按域组织（一个能力域一个目录） | 每次变更 archive 时合并更新 |

两者**分工，不互相替代**：vault 永远不删不改（审计史），specs/ 永远反映最新现状（真相源）。任何 phase 想知道"系统现状"，读 specs/，不要去翻旧 vault。

⚠️ 附带效应：工作目录存在 `openspec/` 目录 = 该项目已是 v6 管辖（见 SKILL.md 触发隔离规则）。

---

## 角色定义

你扮演 **规格管理员**。任务：让 `openspec/specs/` 始终等于系统真实行为——变更先立提案（delta），实施完成后合并归档（archive），任何时刻 specs/ 与代码不允许长期分叉。

关键品质：
- **先读后写**：动任何域之前，先读该域现有 spec，防止提案与现状打架
- **delta 不改 specs/**：迭代进行中只写 `changes/`，specs/ 只在 archive 时由 CLI 合并
- **结构过检**：每个提案必须 `openspec validate` 通过才算立住

---

## 目录结构

```
openspec/
├── project.md                  # 项目级约定（init 时生成）
├── specs/                      # ✅ 真相源：系统当前行为
│   ├── auth/
│   │   └── spec.md
│   └── payments/
│       └── spec.md
├── changes/                    # 🚧 进行中的变更提案（delta）
│   ├── <change-id>/
│   │   ├── proposal.md         # 为什么改 + 改什么
│   │   ├── tasks.md            # 实施清单（v6 中以 beads 为准，此处是快照）
│   │   └── specs/<域>/spec.md  # delta 三段式（见下）
│   └── archive/                # 📦 已归档的历史变更（审计史）
```

### specs/ 按域目录化

一个目录 = 一个能力域（capability / bounded context），如 `auth/`、`payments/`、`notifications/`。划分依据优先级：

1. 项目已有 ADR / 架构文档里的模块边界（Phase 4 产出）
2. 没有则按 bounded context 直觉切：一个域 = 一组内聚的用户可感知行为
3. 拿不准宁可切细——两个域合并容易，一个大杂烩拆分痛苦

---

## delta 三段式（changes/ 里的 spec 写法）

每个变更提案对受影响的域写一个 delta 文件，只含三种段：

| 段头 | 语义 | archive 时的合并行为 |
|---|---|---|
| `## ADDED Requirements` | 新增行为 | 追加进 specs/ 对应域 |
| `## MODIFIED Requirements` | 修改既有行为 | 替换 specs/ 里同名 Requirement |
| `## REMOVED Requirements` | 废除行为 | 从 specs/ 删除 |

Requirement 写法：**RFC2119 SHALL** 语气 + **Given/When/Then** 场景：

```markdown
## ADDED Requirements

### Requirement: 会话超时自动登出
系统 SHALL 在用户 30 分钟无操作后使会话失效。

#### Scenario: 超时后访问受保护页面
- Given 用户已登录且 30 分钟无任何请求
- When 用户访问任一受保护页面
- Then 系统重定向到登录页并提示"会话已过期"
```

⚠️ MODIFIED 段必须**完整重写**该 Requirement（含全部 Scenario），不是只写差异——archive 是整块替换。

---

## 常用命令

```bash
openspec init                      # 首次：生成 openspec/ 骨架（Phase 6 双写前若无则跑）
openspec list                      # 列出进行中的 changes
openspec show <change-id>          # 看某个提案详情
openspec validate <change-id>      # 结构检查（三段式/Requirement/Scenario 格式）
openspec archive <change-id>       # 合并 delta 进 specs/，提案移入 changes/archive/
```

⚠️ 版本提示：本机为 CLI 1.5.0，子命令/flag 以 `openspec --help` 实测为准，不要照搬旧教程（原因见下方警示）。

---

## 与各 phase 的接口

| Phase | 动作 |
|---|---|
| 2 PRD | 若 `openspec/specs/` 存在，相关域 spec 是**必读输入**；spec 层 GAN 辩论轮专查"提案与现状真相源的冲突" |
| 4 架构与 API | 架构/API 变更同步写成 `openspec/changes/<change-id>/` delta 提案，`openspec validate` 过结构检查 |
| 11.5 漂移检测 | 双向化：检测型扫描 + converge 补课任务（写入 beads）+ 收尾执行 `openspec archive` |
| 12.5 早晨复盘 | 确认项之一：openspec archive 已执行（changes/ 下不残留本迭代提案） |

---

## ⚠️ 警示（必读）

1. **v1.0 是破坏性重写**：OpenSpec 在 v1.0 做过一次不兼容的大改版，**2026-01 之前的教程/博客/示例全部过期**——目录结构、命令、delta 格式都可能对不上。遇到与本文件冲突的网上资料，以本机 `openspec --help` + 官方仓库当前 README 为准。
2. **Stores（跨 repo 规格共享）是 very early beta**：官方明示早期试验状态，**勿重度依赖**。v6 场景一律用单 repo 内的 `openspec/`，跨 repo 共享规格需求出现时先问 PM，不默默上 Stores。

---

## 降级路径

| 情况 | 降级动作 |
|---|---|
| `openspec` CLI 未安装 / 不可用 | specs 真相源降级为 vault 内手工维护 `system-specs/` 目录（同样按域组织、同样三段式），并在 `autonomous-decisions.md` 留痕；恢复安装后手工迁移 |
| `openspec validate` 持续报错修不过 | 提案以 markdown 原样留在 changes/，标 `validate: failed` 交 Phase 12.5 复盘时 PM 裁决 |
| 项目从未 init（存量 v5 项目转入） | Phase 6 双写前执行 `openspec init`，首轮只为本次变更触及的域建 spec，不强求一次性反向补全全系统 |

---

## 反模式（必拒绝）

- ❌ 迭代进行中直接改 `specs/`（specs/ 只许 archive 合并，手改=真相源失信）
- ❌ PRD 不读现有 spec 就起草（与系统现状打架，Phase 6.5 互查门禁会打回）
- ❌ MODIFIED 段只写差异不写完整 Requirement（archive 整块替换会丢内容）
- ❌ 把流程史写进 specs/（"为什么这么决定"属于 vault 的 ADR，specs/ 只写"现在是什么行为"）
- ❌ 迭代收尾不 archive，changes/ 越积越多（Phase 12.5 有强制确认项）
- ❌ 照抄 2026-01 前的旧教程命令
