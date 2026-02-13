# Codex Checkpoint（Ghost Snapshot / Undo）机制梳理

本文整理我们前面对 `codex` 的讨论，重点回答：

- 什么是 turn
- checkpoint 是怎么生成和恢复的
- `undo` 怎么触发
- 能不能连续多次回退
- 有哪些边界和限制

---

## 1. 核心结论（先看这个）

1. Codex 的“checkpoint”本质是 **ghost snapshot**（基于 Git 的快照提交对象）。
2. 这个快照是按 **turn 粒度** 创建的（不是按每个工具调用创建）。
3. `Undo` 每次回退 **一个**最近快照；连续触发可连续回退多个快照（栈式）。
4. 当没有可用快照时，会返回 `No ghost snapshot available to undo.`。
5. 该机制依赖 Git 仓库；非 Git 目录通常不会生成可恢复快照。

---

## 2. turn 的定义（本问题最关键）

在这里，turn 可理解为：

- **一次用户请求驱动的一整轮执行周期**（从你发出请求到该轮完成）。

turn 内部可以包含很多步骤，例如：

- 多次模型思考
- 多个工具调用（shell/read/search/apply_patch 等）
- 中途工具返回结果
- 重试或分支处理

这些都仍属于同一个 turn。  
也就是说，“中间拿到结果”**不等于**新 turn。

---

## 3. checkpoint（ghost snapshot）如何创建

### 3.1 创建时机

- 在 turn 开始后、主执行流程进行前，会尝试启动 ghost snapshot 任务。
- 是否真正创建，取决于 feature 开关和运行环境。

### 3.2 开关与默认值

- 功能对应 feature：`undo`（内部是 `Feature::GhostCommit`）。
- 默认值：`false`（默认不开）。

### 3.3 快照内容（高层）

ghost snapshot 不是改你的分支历史，而是创建一个“游离提交对象”作为恢复点。  
它会基于工作树状态捕获可恢复信息，并记录 untracked 相关元数据以支持后续清理策略。

---

## 4. Undo 如何恢复文件状态

Undo 流程可以理解为两步：

1. 找到最近一条 `GhostSnapshot` 记录；
2. 按该快照恢复工作树，并执行新旧 untracked 的清理/保留逻辑。

如果找到并恢复成功：

- 会从历史里移除该快照记录；
- 因此下一次 Undo 会回退到更早快照。

如果找不到快照：

- 直接失败并提示 `No ghost snapshot available to undo.`。

---

## 5. Undo 触发条件：是不是用户输入 `/undo`？

当前代码状态下（本仓库这版 TUI）：

- slash command 里的 `Undo` 入口被注释，`/undo` 未开放为稳定用户命令。
- 但协议层有 `Op::Undo`，系统仍支持 Undo 任务本身。

所以要区分两层：

- **机制层**：支持 Undo（存在 `Op::Undo` 与 `UndoTask`）。
- **当前 TUI 入口层**：`/undo` 这个入口未默认开放。

---

## 6. 能不能多次 Undo？

可以。  
行为是“最近快照优先”的栈式回退：

- 第 1 次 Undo：回到最新 checkpoint
- 第 2 次 Undo：回到上一个 checkpoint
- ...
- 直到没有快照可用

不是“一次性只能回退一次”。

---

## 7. 与 ThreadRollback 的区别（容易混淆）

- `Undo`：偏向 **文件状态回退**（依赖 ghost snapshot）。
- `ThreadRollback`：偏向 **会话历史回退**（回退对话 turn 记录）。

两者都叫“回退”，但目的不同，不要混用概念。

---

## 8. 边界与风险提示

1. **必须在 Git 仓库中**，否则通常不会有可恢复快照。
2. 默认策略会对大体积/特定目录 untracked 内容做保护性排除（可配置）。
3. Undo 是“最近快照回退”，不是“任意命名 checkpoint 跳转”。
4. 工程实践上仍建议配合常规 Git 提交做里程碑备份（可审计、可选点回退）。

---

## 9. 相关代码定位（便于后续继续研究）

- turn 中启动快照：`codex/codex-rs/core/src/codex.rs`
- Undo 任务：`codex/codex-rs/core/src/tasks/undo.rs`
- 快照任务：`codex/codex-rs/core/src/tasks/ghost_snapshot.rs`
- 快照创建/恢复实现：`codex/codex-rs/utils/git/src/ghost_commits.rs`
- feature 定义（`undo` 开关）：`codex/codex-rs/core/src/features.rs`
- 配置项（`ghost_snapshot`）：`codex/codex-rs/core/src/config/mod.rs`
- TUI slash command 状态：`codex/codex-rs/tui/src/slash_command.rs`

---

## 10. 给研究视角的简化心智模型

把它当成：

- 每个 turn 前后系统尽量自动留一张“工作树快照票据”
- Undo 就是按 LIFO 消耗这张票据来恢复
- 能否成功取决于：feature 是否开启、是否 Git 仓库、快照是否可用

这个模型对分析 codex 的“可恢复性”已经足够准确。
