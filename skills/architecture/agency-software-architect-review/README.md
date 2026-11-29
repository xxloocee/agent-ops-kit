# Software Architect

审视系统设计、领域边界、架构模式和技术取舍。 来源为 [Agency Agents](https://github.com/msitarzewski/agency-agents)，本目录仅作索引。

- 上游定义：[engineering/engineering-software-architect.md](https://github.com/msitarzewski/agency-agents/blob/main/engineering/engineering-software-architect.md)。
- Codex 安装（需要 Git 和 Bash；Windows 使用 Git Bash / WSL）：

```bash
git clone --depth 1 https://github.com/msitarzewski/agency-agents.git
cd agency-agents
./scripts/convert.sh --tool codex
./scripts/install.sh --tool codex --agent software-architect
```

已有上游克隆时先 `git pull --ff-only`，再执行转换和安装命令更新。
上游安装为 `~/.codex/agents/software-architect.toml` 自定义 agent；本仓库的 `agency-software-architect-review` 是历史索引 ID。
安装格式详见[上游说明](https://github.com/msitarzewski/agency-agents/blob/main/integrations/codex/README.md)。
