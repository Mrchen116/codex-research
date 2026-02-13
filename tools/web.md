# Tools Category: Web

Codex 的 web search 是 Responses API 的内建 tool type：`web_search`，不是 Codex 自己实现的 handler。

权威来源: tool spec 类型 `codex/codex-rs/core/src/client_common.rs`（`ToolSpec::WebSearch`）；装配开关 `codex/codex-rs/core/src/tools/spec.rs`（`web_search_mode`）；WebSearchMode `codex/codex-rs/protocol/src/config_types.rs`。

## `web_search`
功能: 让模型发起 web search call（cached 或 live）。
描述摘要: `web_search` 是 tool type，不是 function tool；是否启用与 “cached/live” 由 `web_search_mode` 决定。
来源文件: tool spec `codex/codex-rs/core/src/client_common.rs`；装配逻辑 `codex/codex-rs/core/src/tools/spec.rs`。
入参: 无（内建 tool type）。
出参: Responses API 返回 `web_search_call` items（Codex 会映射成事件/turn item，例如 `codex/codex-rs/core/src/event_mapping.rs`）。

模式差异（由 `web_search_mode` 控制）：
- `cached`：`external_web_access=false`
- `live`：`external_web_access=true`
- `disabled`：不装配 `web_search`

备注：
- `client_common.rs` 里有注释：曾经出现过 API 对 `web_search` 报错的情况，因此这里保留了 TODO 说明。
