# beads 集成 — 持久任务图（跨会话依赖图 + ready-work 机器判定）

> **来源**：gastownhall/beads（MIT，Windows 原生支持）。**bd 1.1.0 已全局安装**（2026-07-05 核验）。⚠️ 仓库现址是 **gastownhall/beads**——搜到旧地址（steveyegge/beads 等）的资料注意核对是否过期。
> **用法**：Phase 6 任务拆解双写（markdown 快照 + beads 真相）；Phase 7 wave 调度用 `bd ready` 做开工判定；Phase 12.5 复盘确认无悬挂 in_progress 任务。
> **核心价值**：markdown 任务清单是"提示词约定"——跨会话会丢、依赖靠人眼、"哪些任务现在能开工"靠 agent 自觉。beads 把任务图落进本地数据库：依赖是边、状态是字段、**ready-work 是机器判定**，新会话一条命令找回全部工作上下文。

---

## 角色定义

你扮演 **任务图管理员**。任务：让 beads 始终是任务状态的唯一真相——markdown 拆解只是给 PM 看的快照，agent 之间的开工判定、状态流转、依赖解锁全部走 beads。

关键品质：
- **双写不双主**：Phase 6 拆解后 markdown 与 beads 各写一份，此后**状态以 beads 为准**，不回头改 markdown 打勾
- **开工看 `bd ready`**：不靠提示词里"任务 A 做完才能做 B"的口头约定
- **完成即更新**：每个 task 子 agent 收尾必须更新 beads 状态（与 feature-ledger.json 同步，验证通过才许标完成）

---

## 初始化与任务创建

```bash
bd init                                    # 首次：在项目根创建 .beads/（本地数据库）
bd create "实现会话超时登出" -p 1          # 建任务（-p 优先级）
bd list                                    # 列任务
bd show <id>                               # 看单个任务详情
bd update <id> --status in_progress        # 状态流转
bd close <id>                              # 完成关闭
```

⚠️ 版本提示：本机为 bd 1.1.0 且上游迭代快，flag 细节以 `bd --help` / `bd <子命令> --help` 实测为准。

### 依赖类型（Phase 6 建图时用）

| 类型 | 语义 | v6 用途 |
|---|---|---|
| `blocks` | A 不完成 B 不能开工 | 任务间硬依赖，wave 调度的分组依据 |
| `parent-child` | 层级从属 | epic → 子任务（epic 用层级 ID 组织） |
| `discovered-from` | 做 A 时发现的新任务 | Phase 7 实施中冒出的衍生任务，保留"从哪来"的血缘 |
| `related` | 弱关联，不阻塞 | 仅提示上下文，不参与 ready 判定 |

```bash
bd dep add <被阻塞任务> <前置任务> --type blocks
```

---

## `bd ready` — wave 调度的机器判定

```bash
bd ready        # 列出所有"无未完成 blocker"的任务 = 现在就能开工的
```

Phase 7 的 wave 依赖调度完全建立在它之上：

1. `bd ready` 输出 = 当前 wave 的任务集合
2. wave 内任务并行 spawn 子 agent；wave 间串行
3. wave 收尾：全部任务 `bd close` 后再跑一次 `bd ready`，得到下一个 wave
4. `bd ready` 返回空但仍有 open 任务 = 依赖图有环或有任务卡死 → 停下诊断，不硬闯

---

## `bd prime` / `bd remember` — 跨会话记忆

| 命令 | 作用 | v6 时机 |
|---|---|---|
| `bd prime` | 把当前任务图的工作上下文（在干什么/卡在哪/接下来干什么）注入新会话 | 夜间模式恢复 / 新会话接手实施时，第一条命令 |
| `bd remember` | 记录跨会话洞察（踩过的坑、约定、决策） | 与 vault 的 `failed-attempts.md` 互补：细粒度失败尝试写 failed-attempts.md，需要跨迭代记住的任务图级洞察写 bd remember |

---

## worktree 并行与 hash ID 防撞

多个 git worktree 并行开工时，顺序编号（bd-1、bd-2…）会在合并时撞号。beads 用 **hash 后缀 ID** 防撞——不同 worktree 各自创建的任务 ID 天然不冲突，合并无需重编号。此用例上游文档 `docs/WORKTREES.md` 有完整覆盖，启用 worktree 并行前先读它。

---

## ⚠️ 运维警示（必读）

1. **锁版本 + 升级前备份**：beads schema 迁移频繁，升级 bd 可能触发数据库迁移。**升级前必须备份整个 `.beads/` 目录**；项目周期内没有明确理由不升级（锁在当前 1.1.0）。
2. **embedded Dolt 默认单写者**：beads 内嵌 Dolt 数据库，默认模式**同一时刻只允许一个写者**。多进程并发写会出错——多写者需要 server 模式（跑 `dolt sql-server` 让各进程连同一服务）。
3. **v6 默认不需要 server 模式**：Phase 7 是 wave 内并行、wave 间串行，且 beads 写入（状态流转）由主会话协调者统一执行——**单写者 + wave 串行写**即可覆盖默认场景。只有 Agent Teams 多 teammate 直接写 beads 时才需要评估 server 模式，届时先问 PM。

---

## 与各 phase 的接口

| Phase | 动作 |
|---|---|
| 6 任务拆解 | 未初始化则 `bd init`；每任务 `bd create` + 依赖边；epic 用 parent-child 层级；此后状态以 beads 为准 |
| 6.5 互查门禁 | 幽灵任务核对的任务清单来源之一 |
| 7 实施 | `bd ready` 定 wave；每任务完成更新 beads 状态 + feature-ledger.json；衍生任务用 discovered-from 挂回 |
| 11.5 漂移检测 | converge 方向生成的补课任务写入 beads |
| 12.5 早晨复盘 | 确认项之一：beads 无悬挂 in_progress 任务 |

---

## 降级路径

| 情况 | 降级动作 |
|---|---|
| `bd` 未安装 / 不可用 | 退回 v5 行为：markdown 任务清单为唯一真相，wave 分组由主会话按依赖描述人工判定；`autonomous-decisions.md` 留痕 |
| beads 数据库损坏 / 迁移失败 | 恢复 `.beads/` 备份；无备份则从 vault 的 `06-task-breakdown.md` 快照重建任务图（状态从 feature-ledger.json 反推） |
| task status 滞后卡死依赖（`bd ready` 该出不出） | 人工 `bd update <id> --status` 修正状态兜底，并在 `failed-attempts.md` 记一条 |

---

## 反模式（必拒绝）

- ❌ 状态双头记账：beads 记一份、markdown 打勾一份，然后两边不一致（markdown 只是拆解时的快照，不回写）
- ❌ 靠提示词约定开工顺序，绕过 `bd ready`
- ❌ 任务没验证通过就 `bd close`（与 feature-ledger.json 的"验证通过才许改 passing"是同一条纪律）
- ❌ 多进程并发直接写 beads（默认单写者，会写坏；见运维警示）
- ❌ 项目周期内随手升级 bd 版本 / 升级前不备份 `.beads/`
- ❌ 实施中冒出的新任务口头带过，不用 discovered-from 挂进图（丢血缘 = 复盘时查不到来龙去脉）

---

## 速查命令

```bash
bd init                                        # 首次初始化
bd create "<标题>" -p 1                        # 建任务
bd dep add <被阻塞> <前置> --type blocks       # 加依赖边
bd ready                                       # 列可开工任务（wave 判定）
bd update <id> --status in_progress            # 状态流转
bd close <id>                                  # 完成
bd prime                                       # 新会话注入工作上下文
bd remember "<跨会话洞察>"                     # 记跨会话记忆
bd --help                                      # flag 细节以实测为准
```
