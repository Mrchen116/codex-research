# Codex Tools 笔记索引

目标：把 Codex CLI 暴露给模型的 tool surface（名称/入参/schema/可用条件/行为）按分类写成“可追溯到源码”的笔记。

## 1. 权威入口

- Tool schema 与装配（按 features/model/web_search_mode 决定最终 tool set）：`codex/codex-rs/core/src/tools/spec.rs`
- 各 tool handler 实现：`codex/codex-rs/core/src/tools/handlers/`
- approval + sandbox 编排：`codex/codex-rs/core/src/tools/orchestrator.rs`、`codex/codex-rs/core/src/tools/sandboxing.rs`
- exec policy（prefix rule/审批决策/危险命令 heuristics）：`codex/codex-rs/core/src/exec_policy.rs`

## 2. 分类索引

- Shell 与进程执行：`codex-research/tools/shell.md`
- 文件与补丁（apply_patch/read_file/list_dir/view_image）：`codex-research/tools/filesystem.md`
- 搜索：`codex-research/tools/search.md`
- 工作流（update_plan/request_user_input）：`codex-research/tools/workflow.md`
- 多代理协作（spawn_agent/send_input/wait/close_agent）：`codex-research/tools/collab.md`
- MCP（资源与 MCP tool 调用/审批）：`codex-research/tools/mcp.md`
- Web search（Responses API 内建 web_search）：`codex-research/tools/web.md`

## 3. 关键“可用性开关”（你看笔记时要带着这个）

工具不是固定全开，`build_specs()` 会按下列条件装配：

- shell 工具形态（四选一）：
  - `shell`（数组参数，execvp 风格）
  - `local_shell`（本地壳）
  - `exec_command` + `write_stdin`（UnifiedExec/PTY）
  - `shell_command`（字符串脚本）
  - 来源：`codex/codex-rs/core/src/tools/spec.rs`（`ToolsConfig::new` + `build_specs`）
- `apply_patch` 是否存在：由 model_info 与 feature `ApplyPatchFreeform` 决定
- collab 多代理工具是否存在：feature `Collab`
- `request_user_input` 是否存在：feature `CollaborationModes`
- `grep_files/read_file/list_dir/test_sync_tool` 是否存在：依赖 `model_info.experimental_supported_tools`
- `web_search` 是否存在：依赖 `web_search_mode`（Disabled/Cached/Live）

此外还有两类“非内置固定列表”的工具：
- MCP tools：由 MCP server 提供，名称通常是 `server/tool`（见 `codex-research/tools/mcp.md`）
- dynamic tools：由配置传入的 `DynamicToolSpec`（同样在 `build_specs()` 中注册与分发）
