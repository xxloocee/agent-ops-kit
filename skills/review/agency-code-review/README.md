# Code Reviewer

检查代码变更的正确性、安全性、可维护性和性能问题。 来源为 [Agency Agents](https://github.com/msitarzewski/agency-agents)，本目录仅作索引。

- 上游定义：[engineering/engineering-code-reviewer.md](https://github.com/msitarzewski/agency-agents/blob/main/engineering/engineering-code-reviewer.md)。
- Codex 安装（需要 Git 和 Bash；Windows 使用 Git Bash / WSL）：

```bash
git clone --depth 1 https://github.com/msitarzewski/agency-agents.git
cd agency-agents
./scripts/convert.sh --tool codex
./scripts/install.sh --tool codex --agent code-reviewer
```

已有上游克隆时先 `git pull --ff-only`，再执行转换和安装命令更新。
上游安装为 `~/.codex/agents/code-reviewer.toml` 自定义 agent，实际名称为 `Code Reviewer`。
本目录与 registry 的 `agency-code-review` 仅保留历史索引标识，不提供固定正文或 `SKILL.md`。

从旧版 skill 适配迁移时，先按上述命令安装并确认生成了 `code-reviewer.toml`，
再将原 `~/.codex/skills/agency-code-review/` 整个目录移到技能搜索目录之外备份，
避免两种格式重复启用。使用时按上游名称指定 `Code Reviewer` agent。
安装格式详见[上游说明](https://github.com/msitarzewski/agency-agents/blob/main/integrations/codex/README.md)。
