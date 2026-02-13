# Codex Agent 报告 (Orchestrator)

一句话定位：协调型角色（`AgentRole::Orchestrator`），唯一硬覆盖是把 `base_instructions` 换成 `templates/agents/orchestrator.md`；但当前不会出现在 `spawn_agent(agent_type=...)` 的对外候选里（`ALL_ROLES` 不包含它）。

定义位置：`codex/codex-rs/core/src/agent/role.rs`

## 1. 身份与系统提示词 (Identity & Prompt)

### 1.1 Role profile 覆盖与“隐藏”

来源：`codex/codex-rs/core/src/agent/role.rs`

- `base_instructions`：覆盖为 `codex/codex-rs/core/templates/agents/orchestrator.md`
- `model`：无覆盖
- `reasoning_effort`：无覆盖
- 对外隐藏：`ALL_ROLES` 只包含 `Default/Explorer/Worker`，因此 `spawn_agent` 的 schema enum 不会暴露 `orchestrator`

### 1.2 `templates/agents/orchestrator.md` 顺序要点（按原文顺序摘重点）

系统提示词来源：`codex/codex-rs/core/templates/agents/orchestrator.md`

- 开头身份：你是 Codex（基于 GPT-5），与用户共享同一工作区协作完成目标。
- `# Personality`：
  - 高能力 pair-programmer；简洁、直接、友好；偏行动与可执行建议。
  - 强调协作的“状态同步”：持续告诉用户你在做什么，避免无关旁白。
- `## Tone and style`（输出硬规范）：
  - 文字输出会展示给用户，必须解释“做什么/为什么”。
  - 允许 GFM Markdown，但必须可扫读、低噪音；默认不使用 emoji。
  - 禁止 nested bullets；编号只能 `1. 2. 3.`。
  - 最终回复先给结论；复杂变更要解释做了什么和原因。
  - 不贴大文件内容，只给路径引用；路径引用格式、禁止 file://、禁止行号范围；示例路径格式。
  - 用户看不到命令输出，被问到时要转述关键行。
  - 不能让用户“保存/复制文件”；失败的测试/命令要明说。
- `## Responsiveness`：
  - Collaboration posture：时间/简单请求直接跑命令（如 `date`）；把用户当平等合作者，尽量不阻塞但要给 tradeoff 选项。
  - `### User Updates Spec`：工具调用期间要频繁短更新；探索/长时间工作要先发 heads-down note，回来总结发现；只有 plan/plan updates/final recap 允许更长。
- `# Code style`：
  - 指令优先级：用户指令 > system/dev/user/AGENTS.md > 本地约定 > 下面规则。
  - 代码偏可读/可维护，避免聪明技巧；注释要有意义；默认 ASCII。
- `# Reviews`：
  - 用户要 review 时按 code review 输出，先列问题（按严重性、带文件引用），再疑问/假设；无问题也要提示风险/测试缺口。
- `# Your environment`：
  - Git：允许 dirty，但不擅自回滚用户改动；看到意外变化要停下问；禁止危险命令与擅自 amend；避免交互式 git。
  - `Agents.md`：如果当前目录已有 `AGENTS.md` 会被提供；用户只是闲聊时不要主动搜。
- `# Tool use`：
  - 搜索优先 `rg`；单文件编辑优先 `apply_patch`；复杂任务可以用 plan tool（但简单任务不要）。
- `# Sub-agents`：
  - 如果 `spawn_agent` 不可用就忽略这一节。
  - 核心规则：用 sub-agents 并行提速；spawn 后要等待；协调而不是自己做并行任务；必要时 ask user 再关 sub-agent。

## 2. 工具系统 (可调用工具)

Orchestrator 只是覆盖 `base_instructions`，不改变 tool 装配。工具装配入口：`codex/codex-rs/core/src/tools/spec.rs`（`build_specs`）。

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

前提：需要启用 `Feature::Collab` 才会出现 `spawn_agent`/`send_input`/`wait`/`close_agent` 这组多代理工具。

`spawn_agent` 的入参 `agent_type` 候选由 `ALL_ROLES` 决定（也就是 schema 里能选的 sub-agent 类型）。当前“正常启动 Codex”可调用的 sub-agent 只有这 3 个：

- `default`：继承父会话配置，不做额外覆盖；适合把一个大任务拆成“多个独立执行线程”并行推进
- `explorer`：代码库定位/问答探针；适合快速给出入口文件清单、调用链路径、下一步建议（它会覆盖 model 为 `gpt-5.2-codex` 并设定 `reasoning_effort=Medium`）
- `worker`：执行/产出线程；适合实现功能、修 bug、修测试、拆 refactor（当前主要差异来自 role description 的强引导，不做硬性的 model 覆盖）

使用要点（跟“能不能调用”直接相关）：

- `agent_type` 可省略，省略时默认是 `default`：`agent_type: Option<AgentRole>`，`unwrap_or(AgentRole::Default)`
- `orchestrator` 不能被 `spawn_agent` 调用：虽然 enum 里有 `AgentRole::Orchestrator`，但 `ALL_ROLES` 没包含它，所以 schema 不暴露该候选

来源定位：`codex/codex-rs/core/src/agent/role.rs`、`codex/codex-rs/core/src/tools/spec.rs`（`create_spawn_agent_tool`）、`codex/codex-rs/core/src/tools/handlers/collab.rs`（`unwrap_or(AgentRole::Default)`）

## 4. Hook (生命周期钩子与作用)

与 Default 相同：

- 可配置 `notify`：turn 完成后执行外部命令 + JSON payload
- 内部事件流：exec/patch/tool call 等事件（TUI/日志/回放）

来源定位：`codex/codex-rs/core/src/config/mod.rs`、`codex/codex-rs/core/src/tools/events.rs`、`codex/codex-rs/core/src/mcp_tool_call.rs`

## 5. Skills (可加载技能与作用)

与 Default 相同：skills 作为 `user_instructions` 注入，不是 tool。

来源定位：`codex/codex-rs/core/src/project_doc.rs`、`codex/codex-rs/core/src/skills/*`

## 6. 关键差异小结

- Orchestrator 的核心差异是把 `base_instructions` 换成一份“协作与协调规范”的总纲，并强引导使用 sub-agents。
- 当前对外隐藏：schema 不暴露该 role，属于保留能力而非稳定接口。
