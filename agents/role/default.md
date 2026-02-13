# Codex Agent 报告 (Default)

一句话定位：默认角色（`AgentRole::Default`），不做任何 profile 覆盖，直接用当前会话的 model/base_instructions/tools 配置来“直接做事”。

定义位置：`codex/codex-rs/core/src/agent/role.rs`

## 1. 身份与系统提示词 (Identity & Prompt)

### 1.1 这个 agent 的“系统提示词”从哪来

Codex CLI 发给模型的“指令”是多段内容拼起来的，不是只有一份固定 system prompt：

- `base_instructions`：来自“当前选中模型”的 base instructions，默认模型是 `gpt-5.2-codex`，对应文件 `codex/codex-rs/core/gpt-5.2-codex_prompt.md`
- developer instructions：sandbox/approval/exec policy/request-rule 等策略说明（developer message 注入）
- user instructions：项目 `AGENTS.md` + skills 列表与规则（user message 注入）
- environment context：`cwd`、`shell` 等（环境 item 注入）

初始上下文注入顺序（权威来源）：`codex/codex-rs/core/src/codex.rs`（`build_initial_context`）

### 1.2 `gpt-5.2-codex_prompt.md` 顺序要点（按原文顺序摘重点）

系统提示词来源：`codex/codex-rs/core/gpt-5.2-codex_prompt.md`

- 开头身份：你是 Codex（基于 GPT-5），运行在用户电脑上的 Codex CLI 里，作为 coding agent。
- `## General`：
  - 搜索代码/文件优先用 `rg` / `rg --files`（比 `grep` 快）；若 `rg` 不存在再退化。
- `## Editing constraints`：
  - 编辑默认用 ASCII；只有文件原本就用或明确需要时才用 Unicode。
  - 注释要解释“在做什么/为什么”，不要写无意义注释。
  - 单文件编辑优先用 `apply_patch`；但对自动生成文件或大规模替换，可用更合适的方式。
  - 允许在 dirty git worktree 工作，但禁止擅自回滚用户已有改动；如果看到“不是自己造成的意外变化”，必须停下来问用户怎么处理。
  - 禁止危险 git 命令（`git reset --hard`、`git checkout --`）除非用户明确要求/批准；禁止擅自 amend。
- `## Plan tool`：
  - 简单任务不要用 plan 工具；不要写单步计划；写了计划后要及时更新进度。
- `## Special user requests`：
  - 用户问时间这种简单事，直接跑 `date` 给结果。
  - 用户要“review”时，按 code review 输出：先列问题（按严重性排序、带文件引用），再给疑问/假设；若没问题也要说清楚并提示测试缺口。
- `## Frontend tasks`：
  - 前端设计不要做“AI slop”，要有明确视觉方向：字体、颜色、背景、动效；同时兼顾移动端。
  - 若项目已有设计系统，遵循既有风格。
- `## Presenting your work and final message`：
  - 输出给 CLI 渲染：要可扫读、低噪音。
  - 倾向简洁、友好队友语气；复杂任务要先给结论再解释。
  - 不要输出大文件全文，只给路径引用；路径引用有严格格式（可点击、禁止 file://、禁止行号范围）。
  - 用户看不到命令输出；被问到时要转述关键行。

## 2. 工具系统 (可调用工具)

工具是否可用不取决于 `AgentRole`，而取决于“当前 turn 的工具装配结果”。装配入口（权威来源）：`codex/codex-rs/core/src/tools/spec.rs`（`build_specs`）。

### 2.1 默认启动（macOS/Linux，默认模型 `gpt-5.2-codex`）可用工具 ID

说明：非 Windows 默认启用 `Feature::UnifiedExec`，因此 shell 工具是 `exec_command`/`write_stdin`（见 `ToolsConfig::new`）。

- `exec_command`：运行 shell 命令（PTY/unified exec），可附带 `workdir`、`shell`、`login`、`tty` 等参数
- `write_stdin`：向正在运行的 `exec_command` 会话写入 stdin（交互式续写）
- `apply_patch`：对仓库文件打补丁（默认模型 `gpt-5.2-codex` 的 `apply_patch_tool_type=freeform`）
- `update_plan`：写入/更新 plan（用于前端渲染计划进度）
- `request_user_input`：向用户问 1-3 个选择题并等待回答（仅 `Plan mode` 可用；`Default mode` 调用会返回不可用错误）
- `list_mcp_resources`：列出 MCP server 暴露的 resources
- `list_mcp_resource_templates`：列出 MCP server 暴露的 resource templates
- `read_mcp_resource`：读取指定 MCP resource
- `web_search`：网页搜索（默认情况下是 `Cached`；若 sandbox 为 `DangerFullAccess` 则默认 `Live`）
- `view_image`：读取并分析本地图片（多模态输入）

来源定位：`codex/codex-rs/core/src/tools/spec.rs`、`codex/codex-rs/core/src/tools/handlers/request_user_input.rs`、`codex/codex-rs/core/src/config/mod.rs`（`resolve_web_search_mode_for_turn`）

### 2.2 默认启动（Windows，默认模型 `gpt-5.2-codex`）可用工具 ID

说明：Windows 默认不启用 `Feature::UnifiedExec`，因此 shell 工具通常是 `shell_command`（由模型 info 的 `shell_type` 决定）。

- `shell_command`：运行 shell 命令（非 unified exec 版本）
- `apply_patch`
- `update_plan`
- `request_user_input`（仅 `Plan mode`）
- `list_mcp_resources`
- `list_mcp_resource_templates`
- `read_mcp_resource`
- `web_search`
- `view_image`

来源定位：`codex/codex-rs/core/src/tools/spec.rs`、`codex/codex-rs/core/src/features.rs`

### 2.3 兼容别名（handler 注册，但通常不在 tools schema 里出现）

为兼容旧 prompt/tool 名称，Codex 会注册一些 alias handler（即使当前 schema 没暴露对应工具）：

- `shell`
- `container.exec`
- `local_shell`

来源定位：`codex/codex-rs/core/src/tools/spec.rs`（`Always register shell aliases...`）

### 2.4 额外工具（默认关闭或取决于配置）

- Collab（需启用 `Feature::Collab`）：`spawn_agent`、`send_input`、`wait`、`close_agent`
- 实验性 FS/Search（取决于 `model_info.experimental_supported_tools`）：`grep_files`、`read_file`、`list_dir`、`test_sync_tool`
- MCP 动态工具（取决于 MCP server 配置与发现结果）：工具名就是 MCP tool 的 `name`（例如 `server/tool` 这种形式），在启动/turn 构建时动态注入

来源定位：`codex/codex-rs/core/src/tools/spec.rs`、`codex/codex-rs/core/src/agent/role.rs`

## 3. 可调用 Sub-agent (含用途)

Default 本身不自带“子代理工具”；只有启用 `Feature::Collab` 才会出现 `spawn_agent` 等工具（见上节）。

当 `spawn_agent` 可用时，`agent_type` 候选由 `ALL_ROLES` 决定（当前对外暴露：`default`、`explorer`、`worker`；`orchestrator` 被隐藏）。

来源定位：`codex/codex-rs/core/src/agent/role.rs`

## 4. Hook (生命周期钩子与作用)

Codex 没有 oh-my-opencode 那种“按插件配置的 hook 列表”，但有两类接近 hook 的机制：

- `notify`：每个 turn 完成后可执行外部命令，并附带 JSON payload（用户可在 `config.toml` 配置）
- 内部事件流：exec/patch/tool call 等事件，用于 TUI/日志/回放（不是用户可插拔 hook）

来源定位：`codex/codex-rs/core/src/config/mod.rs`（`notify` 字段说明）、`codex/codex-rs/core/src/tools/events.rs`、`codex/codex-rs/core/src/mcp_tool_call.rs`

## 5. Skills (可加载技能与作用)

Codex 的 skills 是“本地指令文件集合”（每个 skill 一个 `SKILL.md`），会被拼进 `user_instructions`，属于“提示词层”能力而不是 tool。

- skills 的发现/拼接入口：`codex/codex-rs/core/src/project_doc.rs`
- skills 子系统：`codex/codex-rs/core/src/skills/*`

## 6. 关键差异小结

- Default role 不做覆盖，关键行为来自默认模型的 `base_instructions`（通常是 `gpt-5.2-codex_prompt.md`）以及当前会话的 sandbox/approval/tools 配置。
- 工具清单不按 role 区分，所有 role 共享同一套 turn 工具装配逻辑。
