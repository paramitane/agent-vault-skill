# Windows 配置

Windows 上的 `agent-vault` CLI 在 WSL 内运行。请从下面两种方式中**任选一种**作为唯一配置来源，不要同时维护两份副本。

## 需要的三个变量

```text
AGENT_VAULT_ADDR=<agent-vault 服务地址>
AGENT_VAULT_TOKEN=<当前 agent 的长期 token>
AGENT_VAULT_VAULT=identity-<agent-name>
```

实际 token 仅保存在选定的配置源中；排查时只输出变量是否存在（`present` / `missing`），不打印值。

## 方式 A：Windows 用户环境变量（经 `WSLENV` 转发）

在 Windows「编辑账户的环境变量 → 用户变量」中设置以上三个变量，并将下面三项加入 `WSLENV`（用冒号分隔，保留原有项）：

```text
AGENT_VAULT_ADDR/u:AGENT_VAULT_TOKEN/u:AGENT_VAULT_VAULT/u
```

`/u` 表示仅从 Windows 单向传入 WSL。设置后重启终端或宿主客户端再进入 WSL 验证存在性：

```bash
for v in AGENT_VAULT_ADDR AGENT_VAULT_TOKEN AGENT_VAULT_VAULT; do
  [ -n "${!v:-}" ] && echo "$v=present" || echo "$v=missing"
done
```

## 方式 B：Windows 用户目录中的 `agent.env`

将三行变量保存到 `%USERPROFILE%\.agent-vault\agent.env`（无 BOM UTF-8，无引号、无 `export`，仅限当前用户可读，放在 Git 与网盘同步目录之外）。

在 WSL Bash 子 shell 中按以下方式载入并执行命令（变量仅在本次子 shell 内有效）：

```bash
(
  set +x
  set -euo pipefail
  win_profile=$(cmd.exe /d /c 'echo %USERPROFILE%')
  win_profile=${win_profile%$'\r'}
  : "${win_profile:?无法获取 Windows 用户目录}"
  env_file="$(wslpath -u "$win_profile")"/.agent-vault/agent.env
  [[ -r "$env_file" ]] || { echo "Windows agent.env 不可读" >&2; exit 1; }

  declare -A vault_config=()
  while IFS= read -r line || [[ -n "$line" ]]; do
    line=${line%$'\r'}
    case "$line" in
      AGENT_VAULT_ADDR=*|AGENT_VAULT_TOKEN=*|AGENT_VAULT_VAULT=*) ;;
      *) echo "agent.env 格式错误，需要三个 KEY=value 条目" >&2; exit 1 ;;
    esac
    name=${line%%=*}
    [[ ! -v vault_config[$name] ]] || { echo "agent.env 存在重复项：$name" >&2; exit 1 ;;
    vault_config[$name]=${line#*=}
  done < "$env_file"

  for name in AGENT_VAULT_ADDR AGENT_VAULT_TOKEN AGENT_VAULT_VAULT; do
    [[ ${vault_config[$name]:-} =~ [^[:space:]] ]] || { echo "agent.env 缺少 $name" >&2; exit 1 ;;
    export "$name=${vault_config[$name]}"
  done

  export PATH="$HOME/.local/bin:$PATH"
  agent-vault vault discover --vault "$AGENT_VAULT_VAULT"
)
```

## 常见错误处理

- 用户环境变量未传入 WSL：检查 `WSLENV` 是否包含 `/u` 后缀，并用全新启动的进程测试。
- WSL 无法读取 Windows 路径：检查 WSL 互操作与文件权限。
- 缺文件或缺变量：直接报告缺少的配置项名称，由用户补齐。
