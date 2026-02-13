# Codex Agents 笔记索引

目标：按你在 `opencode-research/agents/*` 的写法，把 Codex CLI 的 “agent（AgentRole）” 写成“一 agent 一份 md”，每份都包含：

- `## 1. 身份与系统提示词 (Identity & Prompt)`：按系统提示词原文顺序摘重点
- `## 2. 工具系统 (可调用工具)`：明确列出该 agent 在“正常启动 Codex”时的工具 ID 清单（并标注必要的启用条件/模式限制）
- `## 3. 可调用 Sub-agent (含用途)`
- `## 4. Hook (生命周期钩子与作用)`
- `## 5. Skills (可加载技能与作用)`
- `## 6. 关键差异小结`

## 1. Codex 的 “agent” 在这里指什么

Codex CLI 的 agent 更接近 “角色 profile（AgentRole）”：它通过覆盖 `Config` 的少数字段（比如 model/base_instructions/reasoning_effort）来影响该线程的行为；工具装配不按 role 区分，统一走 turn 的 `build_specs`。

权威来源：

- AgentRole 定义与 profile 覆盖：`codex/codex-rs/core/src/agent/role.rs`
- 默认模型（正常启动）与 model metadata：`codex/codex-rs/core/src/models_manager/model_presets.rs`、`codex/codex-rs/core/models.json`
- 默认模型的 base instructions 文本：`codex/codex-rs/core/gpt-5.2-codex_prompt.md`
- Orchestrator base instructions 模板：`codex/codex-rs/core/templates/agents/orchestrator.md`
- 工具装配（每 turn 的 tool list）：`codex/codex-rs/core/src/tools/spec.rs`
- 初始上下文注入顺序（developer/user/environment）：`codex/codex-rs/core/src/codex.rs`（`build_initial_context`）
- AGENTS.md + skills 拼接：`codex/codex-rs/core/src/project_doc.rs`

## 2. 文件索引（逐 agent）

- `codex-research/agents/role/default.md`
- `codex-research/agents/role/explorer.md`
- `codex-research/agents/role/worker.md`
- `codex-research/agents/role/orchestrator.md`
