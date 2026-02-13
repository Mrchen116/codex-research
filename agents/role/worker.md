# Codex Agent 报告 (Worker)

一句话定位：执行/产出型子代理（`AgentRole::Worker`），通过 role description 强引导“实现/修 bug/修测试/拆 refactor”，但当前不做 model/base_instructions 的硬覆盖。

定义位置：`codex/codex-rs/core/src/agent/role.rs`

## 1. 身份与系统提示词 (Identity & Prompt)

### 1.1 Role profile（Worker 的差异主要是 description）

来源：`codex/codex-rs/core/src/agent/role.rs`

- `model`：无覆盖（继承父会话）
- `reasoning_effort`：无覆盖
- `base_instructions`：无覆盖
- `read_only`：`false`
- `description`（schema 引导重点）：
  - 用于实现/修 bug/修测试/拆大 refactor
  - 需要明确 task ownership（文件/职责）
  - 提醒“你不是唯一在改代码的人”，不要乱碰别人改过的无关内容

### 1.2 默认会用到的 base instructions（以默认模型 `gpt-5.2-codex` 为例）

正常启动默认模型是 `gpt-5.2-codex`，其 base instructions 在：

系统提示词来源：`codex/codex-rs/core/gpt-5.2-codex_prompt.md`

按原文顺序重点：

- 身份：Codex CLI 的 coding agent。
- General：搜文件/搜代码优先 `rg`。
- Editing constraints：ASCII、注释质量、优先 `apply_patch`、dirty git 规则、禁止危险 git/擅自回滚/擅自 amend。
- Plan tool：简单任务别用；不要单步计划；写了要更新。
- Special requests：时间用 `date`；review 按 code review 模式输出。
- Frontend tasks：避免 AI slop；遵循设计系统。
- Presenting：先给结论、低噪音、路径引用规则、命令输出要转述关键行。

## 2. 工具系统 (可调用工具)

Worker 不会因为 role 获得额外工具或被限制工具，工具装配仍由 `build_specs` 决定。

权威来源：`codex/codex-rs/core/src/tools/spec.rs`

### 2.1 默认启动（macOS/Linux，默认模型 `gpt-5.2-codex`）可用工具 ID

- `exec_command`：运行 shell 命令（PTY/unified exec）
- `write_stdin`：向 `exec_command` 会话写 stdin
- `apply_patch`：对仓库文件打补丁
- `update_plan`：更新计划（给前端渲染）
- `request_user_input`：向用户问选择题并等待（仅 `Plan mode`）
- `list_mcp_resources`：列出 MCP resources
- `list_mcp_resource_templates`：列出 MCP resource templates
- `read_mcp_resource`：读取 MCP resource
- `web_search`：网页搜索（默认 cached；danger-full-access 下默认 live）
- `view_image`：本地图片输入/分析

### 2.2 默认启动（Windows，默认模型 `gpt-5.2-codex`）可用工具 ID

- `shell_command`：运行 shell 命令（非 unified exec）
- `apply_patch`
- `update_plan`
- `request_user_input`（仅 `Plan mode`）
- `list_mcp_resources`
- `list_mcp_resource_templates`
- `read_mcp_resource`
- `web_search`
- `view_image`

### 2.3 兼容别名与额外工具（同 Default）

- 兼容别名：`shell`、`container.exec`、`local_shell`
- Collab（需启用 `Feature::Collab`）：`spawn_agent`、`send_input`、`wait`、`close_agent`
- 实验性 FS/Search（取决于 `model_info.experimental_supported_tools`）：`grep_files`、`read_file`、`list_dir`、`test_sync_tool`
- MCP 动态工具：按 MCP tool 的 `name` 动态注入（例如 `server/tool`）

## 3. 可调用 Sub-agent (含用途)

启用 `Feature::Collab` 后，Worker 可以 `spawn_agent`：

- 常见模式：Worker 负责实现与验证；遇到“入口不清晰/要搜 repo”时再派 Explorer 去探针。

说明：`spawn_agent` 当前只暴露 `default`、`explorer`、`worker`（`orchestrator` 被隐藏）。

来源定位：`codex/codex-rs/core/src/agent/role.rs`、`codex/codex-rs/core/src/tools/handlers/collab.rs`

## 4. Hook (生命周期钩子与作用)

与 Default 相同：

- 可配置 `notify`：turn 完成后执行外部命令 + JSON payload
- 内部事件流：exec/patch/tool call 等事件（TUI/日志/回放）

来源定位：`codex/codex-rs/core/src/config/mod.rs`、`codex/codex-rs/core/src/tools/events.rs`、`codex/codex-rs/core/src/mcp_tool_call.rs`

## 5. Skills (可加载技能与作用)

与 Default 相同：skills 作为 `user_instructions` 注入，不是 tool。

来源定位：`codex/codex-rs/core/src/project_doc.rs`、`codex/codex-rs/core/src/skills/*`

## 6. 关键差异小结

- Worker 的差异主要是“role description 引导”，用于把执行工作做扎实（实现/修复/验证）。
- 工具清单与 Default 相同。
