# agent-vault-skill (`agent-vault-shared`) — 已归档 / Archived

> **注意：本仓库已于 2026-12-16 归档并迁移至统一公开仓库 [`paramitane/agent-skills`](https://github.com/paramitane/agent-skills)。**
>
> 请使用新仓库中的 [`skills/agent-vault-shared`](https://github.com/paramitane/agent-skills/tree/main/skills/agent-vault-shared)：
> ```bash
> npx skills add paramitane/agent-skills --skill agent-vault-shared
> ```

---

通用的 `agent-vault` Skill 规范仓库，供各类 AI Agent / Bot 统一学习如何安全地安装 CLI、探测权限、按需取用凭证与申请缺省权限。

## 核心原则

- **凭证只在需要的那一瞬间存在**：不落盘、不写死在仓库或环境变量中、不打印进日志或回复。
- **权限最小化与显式探测**：始终通过 `agent-vault vault discover` 探测当前运行身份的实际权限，缺权时通过 `proposal create` 发起申请，不绕路猜测。
- **不与人类管理员会话混用**：Agent 模式下严格依赖 `AGENT_VAULT_ADDR`、`AGENT_VAULT_TOKEN`、`AGENT_VAULT_VAULT` 三个变量，绝不回落使用本机管理员登录态。

## 安装方式

将本仓库克隆到对应 Agent 运行时的 skills 目录（保持目录名为 `agent-vault-shared`）：

```bash
# 通用 Agent skills 目录
git clone https://github.com/paramitane/agent-vault-skill.git ~/.agents/skills/agent-vault-shared

# Codex CLI
git clone https://github.com/paramitane/agent-vault-skill.git ~/.codex/skills/agent-vault-shared

# Claude Code CLI
git clone https://github.com/paramitane/agent-vault-skill.git ~/.claude/skills/agent-vault-shared
```

安装完成后，引导 Agent 先阅读 [SKILL.md](SKILL.md)，Windows（WSL）环境参考 [references/windows.md](references/windows.md)，常见报错参考 [references/troubleshooting.md](references/troubleshooting.md)。

## 目录结构

```text
.
├── README.md
├── SKILL.md                      # agent-vault-shared 主规范
└── references/
    ├── windows.md                # Windows + WSL 环境变量与 agent.env 配置
    └── troubleshooting.md        # 常见权限、代理、MCP、GitHub 与 ssh-agent 排障
```
