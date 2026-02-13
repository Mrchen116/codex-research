# Tools Category: Filesystem

文件读取/列目录/打补丁/图片注入相关工具。

权威来源：tool schema `codex/codex-rs/core/src/tools/spec.rs`；handlers `codex/codex-rs/core/src/tools/handlers/*`。

## `apply_patch`
功能: 以“受限 diff 语法”修改文件（Add/Delete/Update/Move）。
描述摘要: 会重新解析并校验 patch，再计算变更与审批 key；必要时通过 ToolOrchestrator 走审批与沙箱执行。
来源文件: tool spec `codex/codex-rs/core/src/tools/handlers/apply_patch.rs`（freeform/json）；grammar `codex/codex-rs/core/src/tools/handlers/tool_apply_patch.lark`；handler `codex/codex-rs/core/src/tools/handlers/apply_patch.rs`；runtime `codex/codex-rs/core/src/tools/runtimes/apply_patch.rs`。
入参: freeform 模式为 patch 文本；json 模式为 `{ input: string }`（完整 patch 文本）。
出参: `string`（执行结果摘要）。
备注: `shell`/`exec_command` 会拦截通过命令行伪造的 `apply_patch ...` 并提示改用 tool（避免绕过校验/审批）。

## `read_file`（experimental）
功能: 读本地文件并返回带行号的文本；支持 `slice` 与 `indentation` 两种模式。
描述摘要: `indentation` 模式会围绕 anchor line 做缩进块扩展，尽量返回“可读的结构化片段”。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_read_file_tool`）；handler `codex/codex-rs/core/src/tools/handlers/read_file.rs`。
入参: `file_path: string`（必须绝对路径）, `offset?: number`（1-index）, `limit?: number`, `mode?: "slice"|"indentation"`, `indentation?: { anchor_line?, max_levels?, include_siblings?, include_header?, max_lines? }`。
出参: `string`（多行，格式类似 `L123: ...`）。

## `list_dir`（experimental）
功能: 列出目录（支持 offset/limit/depth），返回树形缩进的相对条目列表。
描述摘要: 先收集并排序，再切片输出；如果还有更多条目会追加 “More than ... entries found”。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_list_dir_tool`）；handler `codex/codex-rs/core/src/tools/handlers/list_dir.rs`。
入参: `dir_path: string`（必须绝对路径）, `offset?: number`（1-index）, `limit?: number`（默认 25）, `depth?: number`（默认 2）。
出参: `string`（首行含 `Absolute path: ...`，后续为条目列表）。

## `view_image`
功能: 把本地图片文件作为“用户消息 content item”注入到当前 turn（用于多模态）。
描述摘要: 校验文件存在且为 file，然后把图片内容作为 ResponseInputItem 注入。
来源文件: schema `codex/codex-rs/core/src/tools/spec.rs`（`create_view_image_tool`）；handler `codex/codex-rs/core/src/tools/handlers/view_image.rs`。
入参: `path: string`（通常由用户提供绝对路径；handler 会 `resolve_path`）。
出参: `string`（固定文本 `attached local image path`）。
