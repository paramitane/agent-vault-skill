---
name: agent-vault-shared
description: agent-vault 基座技能。当 Agent 需要从 agent-vault 取任何业务凭证（API token、Webhook、SSH 私钥、Git 认证）时使用；也用于固定版本安装 agent-vault CLI、探测自身有哪些 vault 权限，以及缺权时发起申请。
compatibility: 需要 agent-vault CLI（外部二进制，不入库；缺失时按正文第 1 步安装，钉版本 v0.39.1 并校验 sha256）。官方仅提供 linux / darwin 构建，Windows 须在 WSL 内运行。运行时须提供 AGENT_VAULT_ADDR、AGENT_VAULT_TOKEN、AGENT_VAULT_VAULT 三个环境变量；Windows 支持通过 WSLENV 或在 WSL 中读取 Windows agent.env，见 references/windows.md。
---

# Agent Vault 基座

## 目的

让 Agent 用统一、可审计的方式取凭证，并保证**业务凭证只在需要的那一瞬间存在**——不落盘、不进持久化环境变量、不进日志、不进 Git 提交。

> 本规范约束的是**从 vault 中取出的业务凭证**（如 SSH 私钥、API token、Webhook URL、PAT）。用于连接 vault 的引导凭证（`AGENT_VAULT_TOKEN`）属于运行时会话凭证：托管运行时由平台注入内存，交互式本机仅允许保存在**单一声明位置**（见「输入」）。

具体任务需要哪个 `<vault>` 和 `<KEY>`，以调用方任务文档（如 `cron.toml`、`PROMPT.md` 或技能声明中的 `x-vault-*`）为准；本 skill 只定义通用取用与安全规范。

## 输入

仅需以下三个环境变量（名称与 `agent-vault` CLI 原生识别的环境变量一致）：

| 变量 | 说明 |
|---|---|
| `AGENT_VAULT_ADDR` | agent-vault 服务地址 |
| `AGENT_VAULT_TOKEN` | 当前 Agent 的长期 token；**设置了它才进入 agent mode** |
| `AGENT_VAULT_VAULT` | 目标身份 vault 名（例如 `identity-<agent-name>`） |

设置了 `AGENT_VAULT_VAULT` 后，多数子命令默认使用该身份 vault，但在示例中显式写出 `--vault <vault>` 更清晰，建议保留。

### 三个变量由谁提供

**形态 A — 托管运行时（调度器 / 容器 / 任务平台）**：由平台通过运行时环境注入内存。

**形态 B — 交互式本机**：由本机环境变量或本机**单一声明文件**提供。每台机器只选择一种来源，不要拆分配置或保留多份副本：

```text
~/.agent-vault/agent.env                # Linux / macOS / WSL；权限 600，不进 Git、不进同步目录
%USERPROFILE%\.agent-vault\agent.env    # Windows；在 WSL 中读取
```

文件内容恰好三行，无引号、无 `export`：

```text
AGENT_VAULT_ADDR=https://<your-agent-vault-host>
AGENT_VAULT_TOKEN=<your-agent-token>
AGENT_VAULT_VAULT=identity-<agent-name>
```

Windows 环境可在 WSL 中读取 `%USERPROFILE%\.agent-vault\agent.env`，或使用 `WSLENV` 的 `/u` 标志转发用户变量，详见 [`references/windows.md`](references/windows.md)。

> **为什么不建议使用 `agent-vault run` 包裹 Agent 进程**：
> 在 agent mode 下，`agent-vault run` 会把长期 `AGENT_VAULT_TOKEN` 拼进 `HTTPS_PROXY` URL 并传递给子进程，且会将流量导入本地 MITM 代理并注入证书环境变量。仅为了取业务凭证时，直接调用 `agent-vault vault credential get` 即可，不要用 `agent-vault run` 包裹整个 Agent 进程。

> **铁律**：三个 `AGENT_VAULT_*` 变量只能来自托管运行时注入，或交互式本机唯一声明的环境变量 / `agent.env`。**严禁**在磁盘其他位置搜寻他人的 `session.json` 或 token 清单顶替使用。

## 工作流程

### 0. 前置检查（每次取凭证前必做）

```bash
export PATH="$HOME/.local/bin:$PATH"

# 形态 B（交互式本机）：环境变量未注入时，从唯一声明文件载入
[ -z "${AGENT_VAULT_ADDR:-}${AGENT_VAULT_TOKEN:-}${AGENT_VAULT_VAULT:-}" ] && [ -r ~/.agent-vault/agent.env ] && { set -a; . ~/.agent-vault/agent.env; set +a; }

command -v agent-vault >/dev/null || { echo "MISSING: agent-vault CLI"; }
: "${AGENT_VAULT_ADDR:?MISSING: AGENT_VAULT_ADDR}"
: "${AGENT_VAULT_TOKEN:?MISSING: AGENT_VAULT_TOKEN}"
: "${AGENT_VAULT_VAULT:?MISSING: AGENT_VAULT_VAULT}"
```

- **CLI 缺失**：按第 1 步安装。
- **变量缺失**：**立即停止**并汇报缺失的变量名等待人工配置，禁止绕路或自行猜测替代凭证。

> ⚠️ **`AGENT_VAULT_TOKEN` 缺失时不会报“缺凭证”，而是静默回落到人类落盘会话**（如报错 `Error: Session requires vault scope`）。遇到此类报错时，先检查三个 `AGENT_VAULT_*` 变量是否真的已注入，不要试图切回管理员会话冒充人类权限。

### 1. 安装 CLI（缺失时）

单文件静态二进制，无外部依赖。**必须固定版本并校验 `sha256`，不要使用 `latest`**：

```bash
VER=0.39.1
ARCH=$(uname -m); case "$ARCH" in x86_64) ARCH=amd64;; aarch64|arm64) ARCH=arm64;; esac
OS=$(uname -s | tr 'A-Z' 'a-z')          # linux | darwin
TGZ="agent-vault_${VER}_${OS}_${ARCH}.tar.gz"

mkdir -p ~/.local/bin && cd "$(mktemp -d)"
curl -fsSL "https://github.com/Infisical/agent-vault/releases/download/v${VER}/${TGZ}" -o "$TGZ"
curl -fsSL "https://github.com/Infisical/agent-vault/releases/download/v${VER}/checksums.txt" -o checksums.txt
grep " ${TGZ}\$" checksums.txt | sha256sum -c - || { echo "校验失败，终止"; exit 1; }

tar -xzf "$TGZ" agent-vault && install -m 0755 agent-vault ~/.local/bin/agent-vault
export PATH="$HOME/.local/bin:$PATH"
agent-vault version
```

已知校验和（v0.39.1）：

| 构建包 | sha256 |
|---|---|
| `linux_amd64` | `746b18407eec0cadd2c3da918a929c5b071e48536eb12588fa1803896d246991` |
| `linux_arm64` | `9f10237807aee914d87f229e7fc92b24699127b24bb8c2dcb3933f0502024712` |
| `darwin_amd64` | `43f0517b931b079a2c5f3543d5824c30290efc42622a561a3c7894c2cb6ad7fe` |
| `darwin_arm64` | `6cb8c758e915a1575221e04cd1610b06f7218500bd15d30f29565d1930826f44` |

- 官方无 Windows 原生构建，Windows 环境必须在 WSL 内执行。
- 首次下载若因网络连续失败 2 次，停止并反馈网络连通性问题，不要无限重试。

### 2. 探测权限

```bash
agent-vault vault discover --vault "$AGENT_VAULT_VAULT"
# 探测指定业务共享 vault（如任务声明需要访问的 vault）：
agent-vault vault discover --vault "<target-vault>"
```

行为规则：
- **agent 模式下无法枚举全部 vault**：`vault list` 会报错，需要探测哪些业务 vault 应以任务定义为准。
- **`--vault` 为必填项**：不带会报 `vault is required in agent mode`。
- **无权限时直接止步**：若返回 `Error: Agent does not have access to vault: <name>`，按第 4 步发起申请或汇报阻塞，不要反复试探。
- **运行时权限唯一真相是 `discover` 输出**，而不是文档里的清单声明。

### 3. 取凭证（即取即用）

共同原则：**凭证只在调用命令/请求的瞬时存在于内存或管道中，不落盘、不长期存进 shell 变量。**

#### 3.1 API Token / Webhook

直接在单次调用中消费，或用后立即释放：

```bash
curl -fsSL -H "Authorization: Bearer $(agent-vault vault credential get <API_TOKEN_KEY> --vault <vault>)" \
  "https://api.example.com/v1/resource"
```

不要长期保留 `TOKEN=$(...)` 在公共 shell 会话中，避免被后续调试输出、子进程或异常堆栈带出。

#### 3.2 SSH 私钥（走 `ssh-add -`，绝不落盘）

```bash
eval "$(ssh-agent -s)"
{ agent-vault vault credential get <SSH_PRIVATE_KEY> --vault "$AGENT_VAULT_VAULT"; echo; } | ssh-add -
ssh-add -l
# ... 执行 SSH / Git 操作 ...
ssh-agent -k
```

> ⚠️ **结尾的 `echo` 不可省略**：可防止库中私钥末尾缺换行导致 `ssh-add` 报 `error loading key "(stdin)": error in libcrypto`。**严禁**重定向写出 `key.pem`。

#### 3.3 Git 提交身份

提交前先确认提交作者信息，避免归因混乱：

```bash
# 临时单次提交（推荐用于本机共用工作区，不修改仓库配置）：
git -c user.name="<author-name>" -c user.email="<agent-email>" commit -m "..."

# 若在一次性托管工作目录中，可读取身份 vault 中的配置设为 --local：
git config --local user.name  "$(agent-vault vault credential get GIT_AUTHOR_NAME  --vault "$AGENT_VAULT_VAULT")"
git config --local user.email "$(agent-vault vault credential get GIT_AUTHOR_EMAIL --vault "$AGENT_VAULT_VAULT")"
```

#### 3.4 Git 推送认证（走 `GIT_ASKPASS`）

使用临时 `GIT_ASKPASS` 脚本按需读取 PAT，**严禁**把 token 拼入 URL（`https://user:TOKEN@host/...`）或写入 `.git/config`：

```bash
ASKPASS=$(mktemp)
cat > "$ASKPASS" <<'EOF'
#!/bin/sh
case "$1" in
  Username*) echo "$GIT_VAULT_USER" ;;
  Password*) agent-vault vault credential get "$GIT_VAULT_KEY" --vault "$GIT_VAULT_NAME" ;;
esac
EOF
chmod 700 "$ASKPASS"

GIT_ASKPASS="$ASKPASS" GIT_TERMINAL_PROMPT=0 \
  GIT_VAULT_USER=agent GIT_VAULT_KEY="<PAT_KEY>" GIT_VAULT_NAME="<vcs-vault>" \
  git push origin HEAD

rm -f "$ASKPASS"
```

> 若通过 `git remote set-url --push` 临时切换 HTTPS 推送地址，推完后记得执行 `git remote set-url --delete --push origin <HTTPS_URL>` 恢复。

### 4. 缺权限时发起申请

遇到缺权限或缺凭证条目时，**禁止绕路**，通过 proposal 发起正式申请：

```bash
agent-vault vault proposal create --vault "<target-vault>" \
  --credential "<KEY>=<凭证用途与签发说明>" \
  --message "<需要该凭证的原因及所属任务>"
```

提交后在回报中说明当前阻塞项与已提交的申请，等待人类管理员审批后再重跑。

### 5. 收尾清理

每次使用凭证后逐项确认清理，任一项未完成必须如实汇报：

| 项目 | 动作 |
|---|---|
| `ssh-agent` | `ssh-agent -k`（只杀自己起的那一个，详见排障第 5 节） |
| `ASKPASS` 临时脚本 | `rm -f "$ASKPASS"` |
| 临时文件 / 后台转发 | 全部删除或终止 |

## 输出与安全边界

- 回帖、日志或文档中引用凭证时**只写键名（如 `<vault>/<KEY>`），严禁出现任何凭证明文**。
- **一律禁止**：把任何凭证写入代码、配置文件、Git commit、日志或对话回复；把 token 拼入 remote URL；私钥落盘；缺权时借用其他账号或人类落盘会话绕过。
- **必须先由人类确认**：向 vault 新增业务凭证（或审批 proposal）、访问任务未声明的额外 vault、CLI 与服务端版本不一致。
