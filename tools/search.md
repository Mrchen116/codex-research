# Tools Category: Search

代码库文本搜索工具。

权威来源: schema `codex/codex-rs/core/src/tools/spec.rs`；handler `codex/codex-rs/core/src/tools/handlers/grep_files.rs`。

## `grep_files`（experimental）
功能: 用 `rg` 搜索内容匹配的文件路径（不返回匹配行），并按修改时间排序输出。
描述摘要: 用 `rg --files-with-matches --sortr=modified` 实现，30s 超时，limit 默认 100、最大 2000。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_grep_files_tool`）；handler `codex/codex-rs/core/src/tools/handlers/grep_files.rs`。
入参: `pattern: string`, `include?: string`（glob）, `path?: string`, `limit?: number`。
出参: `string`（每行一个路径；无结果时返回 `No matches found.` 且 `success=false`）。
备注: 依赖本地 `rg` 可执行文件。
