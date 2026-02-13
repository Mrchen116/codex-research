# Codex Agent 报告 (Explorer)

一句话定位：代码库定位/问答专用子代理（`AgentRole::Explorer`），对 config 做固定覆盖：强制 model 为 `gpt-5.2-codex`，并把 `reasoning_effort` 设为 `Medium`。

定义位置：`codex/codex-rs/core/src/agent/role.rs`

## 1. 身份与系统提示词 (Identity & Prompt)

### 1.1 Role profile 覆盖（Explorer 真正“不同”的地方）

来源：`codex/codex-rs/core/src/agent/role.rs`

- `model`：覆盖为 `gpt-5.2-codex`
- `reasoning_effort`：覆盖为 `Medium`
- `base_instructions`：不覆盖（仍取决于当前 model 的 base instructions）
- `description`：在 `spawn_agent(agent_type=explorer)` 的 schema 里作为说明文字，提示“优先用 explorer、并行跑、信任结果无需二次验证”等

### 1.2 `gpt-5.2-codex_prompt.md` 顺序要点（Explorer 默认会用到）

因为 Explorer 强制 model 为 `gpt-5.2-codex`，默认会使用这份 base instructions：

系统提示词来源：`codex/codex-rs/core/gpt-5.2-codex_prompt.md`

- 开头身份：你是 Codex（基于 GPT-5），运行在用户电脑上的 Codex CLI 里，作为 coding agent。
- `## General`：搜索代码/文件优先用 `rg` / `rg --files`。
- `## Editing constraints`：
  - 默认 ASCII；注释要解释“在做什么/为什么”。
  - 单文件编辑优先 `apply_patch`（但自动生成/大规模替换可用更合适方式）。
  - dirty git worktree 允许但不擅自回滚用户改动；遇到“不是自己造成的意外变化”要停下问用户。
  - 禁止危险 git 命令（`git reset --hard`、`git checkout --`）除非用户明确要求/批准；不擅自 amend。
- `## Plan tool`：简单任务别用；不写单步计划；写了要更新。
- `## Special user requests`：时间用 `date`；review 输出按 code review 模式（先问题再疑问/假设）。
- `## Frontend tasks`：避免 AI slop；有明确视觉方向；遵循既有设计系统。
- `## Presenting your work and final message`：输出可扫读；先给结论；不贴大文件；严格路径引用；用户看不到命令输出要转述关键行。

## 2. 工具系统 (可调用工具)

Explorer 不会因为 role 获得额外工具或被限制工具，工具装配仍由 `build_specs` 决定。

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
- `apply_patch`：对仓库文件打补丁
- `update_plan`：更新计划（给前端渲染）
- `request_user_input`：向用户问选择题并等待（仅 `Plan mode`）
- `list_mcp_resources`：列出 MCP resources
- `list_mcp_resource_templates`：列出 MCP resource templates
- `read_mcp_resource`：读取 MCP resource
- `web_search`：网页搜索
- `view_image`：本地图片输入/分析

### 2.3 兼容别名与额外工具（同 Default）

- 兼容别名：`shell`、`container.exec`、`local_shell`
- Collab（需启用 `Feature::Collab`）：`spawn_agent`、`send_input`、`wait`、`close_agent`
- 实验性 FS/Search（取决于 `model_info.experimental_supported_tools`）：`grep_files`、`read_file`、`list_dir`、`test_sync_tool`
- MCP 动态工具：按 MCP tool 的 `name` 动态注入（例如 `server/tool`）

来源定位：`codex/codex-rs/core/src/tools/spec.rs`

## 3. 可调用 Sub-agent (含用途)

当启用 `Feature::Collab` 后，Explorer 可以继续 `spawn_agent`：

- 常见模式：并行开多个 Explorer 做 repo 探针，汇总“入口点/文件清单/下一步建议”，再交给 Worker 做实现与验证。

说明：`spawn_agent` 的 role 候选当前只暴露 `default`、`explorer`、`worker`（`orchestrator` 被隐藏）。

来源定位：`codex/codex-rs/core/src/agent/role.rs`、`codex/codex-rs/core/src/tools/handlers/collab.rs`

## 4. Hook (生命周期钩子与作用)

与 Default 相同：

- 可配置 `notify`：turn 完成后执行外部命令 + JSON payload
- 内部事件流：exec/patch/tool call 等事件（TUI/日志/回放）

来源定位：`codex/codex-rs/core/src/config/mod.rs`、`codex/codex-rs/core/src/tools/events.rs`、`codex/codex-rs/core/src/mcp_tool_call.rs`

## 5. Skills (可加载技能与作用)

与 Default 相同：skills 作为 `user_instructions` 注入，属于提示词层能力，不是 tool。

来源定位：`codex/codex-rs/core/src/project_doc.rs`、`codex/codex-rs/core/src/skills/*`

## 6. 关键差异小结

- Explorer 的差异来自 profile 覆盖（强制 model + reasoning_effort）和 schema description 的强引导。
- 工具清单与 Default 相同。
