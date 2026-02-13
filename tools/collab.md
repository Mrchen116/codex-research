# Tools Category: Collab（多代理）

多代理协作工具：spawn 子代理，发送消息，等待完成，关闭代理。

权威来源: tool schema `codex/codex-rs/core/src/tools/spec.rs`；handler `codex/codex-rs/core/src/tools/handlers/collab.rs`；AgentRole `codex/codex-rs/core/src/agent/role.rs`。

## `spawn_agent`
功能: 创建一个子代理线程并返回 `agent_id`。
描述摘要: 会复制父 turn 的 config（base_instructions/model/provider/approval/sandbox 等），再应用 `agent_type` 的 profile 覆盖。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_spawn_agent_tool`）；handler `codex/codex-rs/core/src/tools/handlers/collab.rs`（`spawn` 模块）。
入参: `message: string`（不能为空）, `agent_type?: "default"|"explorer"|"worker"`（候选来自 `AgentRole::enum_values()`）。
出参: `string`（JSON：`{"agent_id":"..."}`）。
备注: 有 thread spawn depth limit，超过会拒绝；接近上限时会在子代理 config 里禁用 `Collab` feature 以阻止继续 spawn。

## `send_input`
功能: 给已存在的子代理发送消息，可选择 interrupt。
描述摘要: `interrupt=true` 时会先打断子代理当前任务，再投递新 prompt。
来源文件: `codex/codex-rs/core/src/tools/handlers/collab.rs`（`send_input` 模块）。
入参: `id: string`, `message: string`（不能为空）, `interrupt?: boolean`（默认 false）。
出参: `string`（JSON：`{"submission_id":"..."}`）。

## `wait`
功能: 等待一个或多个子代理到达最终状态（可超时）。
描述摘要: `ids` 支持多个，返回 status 映射；超时会标记 `timed_out=true`。
来源文件: `codex/codex-rs/core/src/tools/handlers/collab.rs`（`wait` 模块）。
入参: `ids: string[]`（非空）, `timeout_ms?: number`（默认 30000，最小 10000，最大 300000）。
出参: `string`（JSON：包含 `status` 映射与 `timed_out`）。
备注: 设计上鼓励较长 timeout（分钟级）以避免 busy polling。

## `close_agent`
功能: 关闭子代理并返回最后状态。
描述摘要: 若子代理未 shutdown，会请求 shutdown；返回 JSON status。
来源文件: `codex/codex-rs/core/src/tools/handlers/collab.rs`（`close_agent` 模块）。
入参: `id: string`。
出参: `string`（JSON：包含 `status`）。
