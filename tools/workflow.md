# Tools Category: Workflow

流程控制类工具（计划展示、结构化提问）。注意：`update_plan` 与 “Plan mode” 是两件事。

权威来源: `update_plan`（`codex/codex-rs/core/src/tools/handlers/plan.rs`）、`request_user_input`（`codex/codex-rs/core/src/tools/handlers/request_user_input.rs`）、Plan mode 模板（`codex/codex-rs/core/templates/collaboration_mode/plan.md`）。

## `update_plan`
功能: 更新计划/清单（给客户端渲染用），不是进入/退出 Plan mode 的开关。
描述摘要: handler 主要把 plan 作为事件发送给客户端；模型侧输出固定为 `Plan updated`。
来源文件: tool spec + handler `codex/codex-rs/core/src/tools/handlers/plan.rs`。
入参: `plan: { step: string, status: "pending"|"in_progress"|"completed" }[]`, `explanation?: string`。
出参: `string`（固定文本 `Plan updated`）。
备注: 在 Plan mode（`ModeKind::Plan`）中调用会直接报错（明确禁止）。

## `request_user_input`
功能: 向用户发起 1-3 个多选题并等待响应。
描述摘要: tool 只在 Plan mode 可用；并强制每题提供非空 options，且自动添加 “Other” 选项能力。
来源文件: tool spec `codex/codex-rs/core/src/tools/spec.rs`（`create_request_user_input_tool`）；handler `codex/codex-rs/core/src/tools/handlers/request_user_input.rs`。
入参: `questions: { id, header, question, options: { label, description }[] }[]`。
出参: `string`（JSON 序列化的 response，包含 answers 映射）。
备注: 非 Plan mode 会直接拒绝；任何 question 的 options 为空也会拒绝。
