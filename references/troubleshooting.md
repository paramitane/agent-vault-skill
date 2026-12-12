# agent-vault 常见排障

收集「报错现象与真实根因容易混淆」的五类典型问题。

## 目录

1. [`Member role required`](#1-member-role-required)：用户主体与 Agent 主体权限分离
2. [`Client.Timeout exceeded`](#2-clienttimeout-exceeded-while-awaiting-headers)：写操作被代理截断
3. [MCP 子进程拿不到凭证](#3-mcp-子进程拿不到凭证)：通过包装脚本现取注入
4. [`Repository not found`](#4-repository-not-found)：仓库不存在与无权访问提示相同
5. [多个会话共用一台机器](#5-多个会话共用一台机器ssh-agent-不是你的)：只清理自己的 `ssh-agent`

---

## 1. `Member role required`

人类用户主体与 Agent 主体在权限模型上完全分离：

| 命令 | 角色对象 | 含义 |
|---|---|---|
| `agent-vault vault user list --vault <name>` | 人类用户（如 `admin`） | 管理 vault 元数据（列用户、改角色、管理条目） |
| `agent-vault vault agent list --vault <name>` | Agent 身份（`proxy` / `member` / `admin`） | **执行 `credential get` 读取密文必须具备 `member`（或以上）角色** |

- **常见误区**：用人类的登录会话执行 `credential get` 会报 `Member role required`，即便 `discover` 能过也一样。或者创建 Agent 时只给了默认的 `proxy` 角色而未指定 `:member`（例如 `agent-vault agent create <bot> --vault <vault>:member`）。
- **正确做法**：确保使用完整的三个 `AGENT_VAULT_*` 变量以 Agent 身份运行，且目标 vault 上该 Agent 拥有 `member` 权限。
- **切勿随意 `agent rotate`**：`agent rotate` 会立即作废旧 token，可能打断正在运行的守护进程或定时任务。

---

## 2. `Client.Timeout exceeded while awaiting headers`

配置了 `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` 但 `NO_PROXY` 未包含 vault 主机时，可能出现**只读命令正常（`discover`/`get`），写操作（`credential set`/`proposal create`）必定超时**。

**处理方式**：对写操作单独剥离代理变量，或把 vault 主机加入 `NO_PROXY`：

```bash
env -u HTTP_PROXY -u http_proxy -u HTTPS_PROXY -u https_proxy -u ALL_PROXY -u all_proxy \
  agent-vault vault proposal create --vault <vault> ...
# 或
NO_PROXY="localhost,127.0.0.1,<vault-host>" agent-vault ...
```

---

## 3. MCP 子进程拿不到凭证

Agent 运行时派生 MCP 子进程时往往不会透传全部宿主机配置，或配置文件中写了 `${TOKEN}` 占位符却未展开。

**处理方式**：使用一层最小包装脚本，在启动 MCP server 的瞬间从配置源载入三个 `AGENT_VAULT_*` 变量并现取凭证后 `exec`：

```bash
#!/bin/sh
set -a; [ -r ~/.agent-vault/agent.env ] && . ~/.agent-vault/agent.env; set +a
export PATH="$HOME/.local/bin:$PATH"
TARGET_TOKEN="$(agent-vault vault credential get <CREDENTIAL_KEY> --vault <vault>)"
export TARGET_TOKEN
exec <mcp-server> stdio
```

凭证仅存活于该 MCP 子进程生命周期内，不落盘、不写入静态配置文件。

---

## 4. `Repository not found`

GitHub 对「仓库不存在」和「当前 token/SSH 身份无权限」均返回 `Repository not found`。

常见原因排查：
1. 用 `ssh -T git@github.com` 确认 SSH 身份，用 `curl -fsSL -H "Authorization: Bearer <PAT>" https://api.github.com/user` 确认 PAT 归属账号。
2. 若仓库所有者与提交推送者不是同一个账号，需要由 owner 授予协作者写权限（`collaborators`）且被邀请方在 GitHub 接受邀请后，SSH 直推才会通；此前只能用 owner 的 PAT 走 `GIT_ASKPASS` over HTTPS 推送。
3. 当 owner 是个人账号（User）而非 Organization 时，调用 API 建仓走 `POST /user/repos`（不要传 `organization` 字段，否则会 404）。

---

## 5. 多个会话共用一台机器：`ssh-agent` 不是你的

多会话并行时，机器上可能同时存在多个 `ssh-agent` 进程，全局 `kill $(pgrep -x ssh-agent)` 会打断其他会话的 SSH 操作。

- **只清理自己启动的实例**：使用子 shell 配合 `trap` 精准清理当前 `SSH_AGENT_PID`：
  ```bash
  (
    eval "$(ssh-agent -s)"
    trap 'ssh-agent -k' EXIT
    { agent-vault vault credential get <SSH_PRIVATE_KEY> --vault "$AGENT_VAULT_VAULT"; echo; } | ssh-add -
    # ... 执行本次 Git/SSH 操作 ...
  )
  ```
- 检查是否退出时，核对记录的自身 `$SSH_AGENT_PID`，不要按进程名模糊匹配。
