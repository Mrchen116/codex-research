# Codex 沙箱机制

Codex 在 exec/shell 工具调用时，会使用**进程级沙箱**限制子进程的权限，实现「读全盘、只写 workspace」的细粒度控制。

**核心结论**：三平台都**不使用容器**，子进程直接运行在宿主机上，通过各自系统的内核/用户态机制做权限限制。

---

## 总览

| 平台 | 实现方式 | 是否挂载 | 读权限 | 写权限 | 网络控制 | 环境变量 |
|------|----------|----------|--------|--------|----------|----------|
| macOS | Seatbelt | 否 | 全盘读 | 仅 workspace、/tmp、TMPDIR | 由策略决定；无网络时注入禁网标记 | 由 `ShellEnvironmentPolicy` 构建（默认 `inherit=All`） |
| Linux | Bubblewrap / Landlock | Bubblewrap 是，Landlock 否 | 全盘读 | 仅 workspace、/tmp 等 | seccomp/bwrap 组合限制网络 syscall | 同左（先清空，再按策略注入） |
| Windows | RestrictedToken + ACL | 否 | **白名单**（见下） | 仅 allow 列表 | 通过环境变量与策略禁网（如代理/索引禁用） | 同左，另有 Windows 兼容处理（PATH/PATHEXT 等） |

---

## macOS：Seatbelt

### 机制

使用系统自带的 `/usr/bin/sandbox-exec`，在子进程上应用 Seatbelt 策略。**无挂载**，进程看到的是宿主机真实文件系统。

### 关键代码

- `codex-rs/core/src/seatbelt.rs`
- 策略：`(allow file-read*)` 全盘读 + `(allow file-write* (subpath WRITABLE_ROOT_0))` 限定写路径

### 执行流程

```
Codex 进程
  → spawn: /usr/bin/sandbox-exec -p "<policy>" -DWRITABLE_ROOT_0=/path -- bash -c "python xxx.py"
  → 子进程在同一台机器、同一套文件系统上运行
  → 每次 open/read/write 时，内核根据 Seatbelt 策略检查放行或拒绝
```

### Conda 等环境

可直接使用，因进程在宿主机上，conda 路径可读。写入 workspace 正常；若需 `pip install` 到 conda 环境，需配置 `writable_roots` 或关闭沙箱。

---

## Linux：Bubblewrap / Landlock

### 两套实现

#### 1. Bubblewrap 管道（默认/新）

- 使用 bubblewrap (`bwrap`)
- **有挂载**：`--ro-bind / /` 把根目录以只读挂进新 namespace，再对 workspace、/tmp 等用 `--bind` 覆盖为可写
- 读全盘：整机 `/` 被 ro-bind 进去

**关键代码**：`codex-rs/linux-sandbox/src/bwrap.rs`

```text
mount 顺序：
1. --ro-bind / /       # 整机只读
2. --bind <root> <root>  # 可写根覆盖
3. --ro-bind <subpath>   # .git、.codex 等再强制只读
```

#### 2. Legacy Landlock 路径

- 不用 bubblewrap，**无挂载**
- 用 Landlock LSM 在 syscall 层限制，类似 macOS Seatbelt
- `path_beneath_rules(&["/"], access_ro)`：全盘只读
- `path_beneath_rules(&writable_roots, access_rw)`：可写路径

**关键代码**：`codex-rs/linux-sandbox/src/landlock.rs`

---

## Windows：RestrictedToken + ACL

### 机制

- 创建**沙箱用户**，用 `CreateProcessAsUserW` / `CreateProcessWithLogonW` 以该用户启动子进程
- 通过**文件 ACL** 控制该用户对路径的读写权限
- **无挂载**，子进程在宿主机上、访问宿主机文件系统

### 读权限：白名单（非全盘）

读权限仅授给以下路径（`gather_read_roots`）：

- `C:\Windows`、`C:\Program Files`、`C:\Program Files (x86)`、`C:\ProgramData`
- `USERPROFILE`（用户主目录）
- 当前 workspace、`writable_roots`

**关键代码**：`codex-rs/windows-sandbox-rs/src/setup_orchestrator.rs` 中的 `gather_read_roots`

### 写权限

- **allow**：workspace、writable_roots、TEMP/TMP → `add_allow_ace`
- **deny**：`.git`、`.codex` → `add_deny_write_ace`

**关键代码**：`codex-rs/windows-sandbox-rs/src/allow.rs`、`lib.rs`

### Conda 等环境

Conda 通常在 `%USERPROFILE%` 下，在读白名单内，一般可用。若装在 `D:\conda` 等，需将路径加入 `writable_roots` 才能被读取。

---

## 三平台共性

1. **进程在宿主机**：无容器、无 VM，子进程与宿主同一内核
2. **细粒度读写分离**：读可放开（Mac/Linux 全盘；Windows 白名单），写仅限 workspace 等
3. **网络可按策略关闭**：不仅是文件权限，网络能力也会被限制
4. **保护敏感路径**：`.git`、`.codex` 等不可写，降低权限 escalation 风险

---

## 环境变量机制（新增）

### 结论

- 子进程**不是直接继承**父进程环境变量；
- 启动时会先 `env_clear()`，再注入一份由策略构建后的 env；
- 默认策略是 `inherit=All`，所以看起来像“几乎全继承”；
- 但可以切换成 `Core` 或 `None`，并配合 `exclude/include_only/set` 做过滤与注入。

### 关键代码

- `codex-rs/core/src/spawn.rs`：`cmd.env_clear(); cmd.envs(env);`
- `codex-rs/core/src/exec_env.rs`：`create_env()` 基于 `std::env::vars()` + 策略生成 env
- `codex-rs/core/src/config/types.rs`：`ShellEnvironmentPolicy`、`ShellEnvironmentPolicyInherit`（默认 `All`）

### 策略要点

1. `inherit=All/Core/None` 决定初始变量集合；
2. 可配置默认敏感词过滤（`*KEY*`、`*SECRET*`、`*TOKEN*`）；
3. `exclude` 继续排除，`set` 注入覆盖，`include_only` 最终白名单收敛；
4. 沙箱还会注入内部变量（如线程 ID、禁网标记）。

---

## 网络控制机制（新增）

### 结论

- 沙箱不只管“读写权限”，还管网络能力；
- 当策略不允许网络时，会注入禁网环境标记（如 `CODEX_SANDBOX_NETWORK_DISABLED=1`）；
- Linux 下通常还会配合 seccomp/bwrap 限制网络相关 syscall；
- Windows 路径会额外注入一组禁网相关环境变量（例如代理/索引相关配置）辅助阻断网络访问。

### 关键代码

- `codex-rs/core/src/spawn.rs`：根据 `sandbox_policy.has_full_network_access()` 注入禁网变量
- `codex-rs/core/src/sandboxing/mod.rs`：同样在沙箱准备阶段处理禁网 env
- `codex-rs/linux-sandbox/src/`：bwrap/seccomp/landlock 组合限制能力
- `codex-rs/windows-sandbox-rs/src/env.rs`：`apply_no_network_to_env` 相关处理

---

## 相关代码路径

| 模块 | 路径 |
|------|------|
| SandboxPolicy 定义 | `codex-rs/protocol/src/protocol.rs` |
| 沙箱类型枚举 | `codex-rs/core/src/exec.rs` (SandboxType) |
| macOS Seatbelt | `codex-rs/core/src/seatbelt.rs` |
| Linux bwrap | `codex-rs/linux-sandbox/src/bwrap.rs` |
| Linux Landlock | `codex-rs/linux-sandbox/src/landlock.rs` |
| Windows ACL / 执行 | `codex-rs/windows-sandbox-rs/` |
