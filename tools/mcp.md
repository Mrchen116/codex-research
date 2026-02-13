# Tools Category: MCP

MCP（Model Context Protocol）相关能力分两类：
1) 资源读取工具（`list_mcp_resources` 等），用于“拿上下文”
2) MCP server 暴露的动态 tools（形如 `server/tool`），用于“做动作”

权威来源: MCP tool 调用与审批 `codex/codex-rs/core/src/mcp_tool_call.rs`；MCP tool handler `codex/codex-rs/core/src/tools/handlers/mcp.rs`；MCP resource handler `codex/codex-rs/core/src/tools/handlers/mcp_resource.rs`；tool schema `codex/codex-rs/core/src/tools/spec.rs`。

## `list_mcp_resources`
功能: 列出 MCP servers 提供的资源（可分页）。
描述摘要: 未指定 `server` 时会汇总所有 server 的 resources；指定后会返回 next_cursor 以支持分页。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_list_mcp_resources_tool`）；handler `codex/codex-rs/core/src/tools/handlers/mcp_resource.rs`。
入参: `server?: string`, `cursor?: string`。
出参: `string`（JSON：resources 列表 + `next_cursor?`）。

## `list_mcp_resource_templates`
功能: 列出 MCP 资源模板（可分页）。
描述摘要: 与 `list_mcp_resources` 类似，但对象是 template。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_list_mcp_resource_templates_tool`）；handler `codex/codex-rs/core/src/tools/handlers/mcp_resource.rs`。
入参: `server?: string`, `cursor?: string`。
出参: `string`（JSON：resource_templates 列表 + `next_cursor?`）。

## `read_mcp_resource`
功能: 读取某个资源的内容。
描述摘要: 通过 MCP server + uri 定位资源并返回 ReadResourceResult。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_read_mcp_resource_tool`）；handler `codex/codex-rs/core/src/tools/handlers/mcp_resource.rs`。
入参: `server: string`, `uri: string`。
出参: `string`（JSON：ReadResourceResult）。

## 动态 MCP tools（`server/tool`）

Codex 会把 MCP server 的 tool schema 转成 OpenAI Responses API 的 function tool：
- 转换入口：`codex/codex-rs/core/src/tools/spec.rs`（`mcp_tool_to_openai_tool`）
- 执行入口：`codex/codex-rs/core/src/tools/handlers/mcp.rs` -> `handle_mcp_tool_call`

### MCP tool 审批（重点）

来源：`codex/codex-rs/core/src/mcp_tool_call.rs`

仅在特定情况下会弹审批（并且支持 “Approve this Session” 记忆）：
- 只对 `CODEX_APPS_MCP_SERVER_NAME`（codex apps server）生效
- 非 full access mode（`approval_policy=Never` 且 sandbox=DangerFullAccess/ExternalSandbox 时跳过）
- tool annotations 满足：
  - `read_only_hint == Some(false)`
  - 且 `destructive_hint == Some(true)` 或 `open_world_hint == Some(true)`

审批 UI 走 `request_user_input`（即使当前不是 Plan mode，这里是“系统内部”请求，不是模型直接调用 tool）。
