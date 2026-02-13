# Tools Category: Shell

命令执行相关工具。注意：同一类能力有多套实现（`shell`/`shell_command`/`local_shell`/`exec_command`），最终启用哪套由 `ToolsConfig`/features 决定（见 `codex/codex-rs/core/src/tools/spec.rs` 的 `build_specs()`）。

## `shell`
功能: 执行命令数组（类 execvp 参数），返回输出。
描述摘要: 走 approvals + sandbox 编排（必要时提示用户审批/升级权限），并以统一格式输出 stdout/stderr 与退出码。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_shell_tool`）；handler `codex/codex-rs/core/src/tools/handlers/shell.rs`。
入参: `command: string[]`, `workdir?: string`, `timeout_ms?: number`, `sandbox_permissions?: "use_default"|"require_escalated"`, `justification?: string`, `prefix_rule?: string[]`（仅 RequestRule feature）。
出参: `string`（格式化文本，含 stdout/stderr、退出码、耗时等）。

## `shell_command`
功能: 执行一段 shell script 字符串（由 session 的用户 shell 包装为 `bash -lc`/`zsh -lc` 等），返回输出。
描述摘要: 与 `shell` 同一执行链路，但入参是字符串脚本（更贴近人类写法）。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_shell_command_tool`）；handler `codex/codex-rs/core/src/tools/handlers/shell.rs`。
入参: `command: string`, `workdir?: string`, `login?: boolean`（默认 true）, `timeout_ms?: number`, `sandbox_permissions?`, `justification?`, `prefix_rule?`。
出参: `string`（格式化文本，含 stdout/stderr、退出码、耗时等）。

## `local_shell`
功能: 本地 shell 形态（tool spec 是 `local_shell` 类型；handler 与 `shell` 同源）。
描述摘要: payload 形态不同（harness 内部细节），但执行与审批语义等价于 `shell`。
来源文件: tool spec 类型 `codex/codex-rs/core/src/client_common.rs`（`ToolSpec::LocalShell`）；handler `codex/codex-rs/core/src/tools/handlers/shell.rs`。
入参: 同 `shell`（概念等价）。
出参: 同 `shell`。

## `exec_command`
功能: UnifiedExec 版命令执行（PTY + 可持续会话），返回 output chunk 或 session_id。
描述摘要: 适合长时间/交互式进程；通过 `write_stdin` 续写输入并增量取回输出。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_exec_command_tool`）；handler `codex/codex-rs/core/src/tools/handlers/unified_exec.rs`。
入参: `cmd: string`, `workdir?: string`, `shell?: string`, `login?: boolean`（默认 true）, `tty?: boolean`（默认 false）, `yield_time_ms?: number`（默认 10000）, `max_output_tokens?: number`, `sandbox_permissions?`, `justification?`, `prefix_rule?`。
出参: `string`（格式化文本，含 `Chunk ID/Wall time/exit code/session ID/Output` 等段落）。
备注: 若请求 `sandbox_permissions=require_escalated` 且 `approval_policy != OnRequest` 会直接拒绝；并会拦截通过 shell 伪造的 `apply_patch` 调用（提示改用 `apply_patch` tool）。

## `write_stdin`
功能: 向 `exec_command` 创建的会话写入 stdin，或在 `chars=""` 时轮询输出。
描述摘要: 用于驱动 PTY 会话继续运行与读取增量输出。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_write_stdin_tool`）；handler `codex/codex-rs/core/src/tools/handlers/unified_exec.rs`。
入参: `session_id: number`, `chars?: string`, `yield_time_ms?: number`（默认 250）, `max_output_tokens?: number`。
出参: `string`（格式化文本，同 `exec_command`）。
