# Reality Checker

根据实际文件、截图和执行证据核对功能完成度与上线准备情况。 来源为 [Agency Agents](https://github.com/msitarzewski/agency-agents)，本目录仅作索引。

- 上游定义：[testing/testing-reality-checker.md](https://github.com/msitarzewski/agency-agents/blob/main/testing/testing-reality-checker.md)。
- Codex 安装（需要 Git 和 Bash；Windows 使用 Git Bash / WSL）：

```bash
git clone --depth 1 https://github.com/msitarzewski/agency-agents.git
cd agency-agents
./scripts/convert.sh --tool codex
./scripts/install.sh --tool codex --agent reality-checker
```

已有上游克隆时先 `git pull --ff-only`，再执行转换和安装命令更新。
上游安装为 `~/.codex/agents/reality-checker.toml` 自定义 agent；本仓库的 `agency-reality-checker` 是历史索引 ID。
安装格式详见[上游说明](https://github.com/msitarzewski/agency-agents/blob/main/integrations/codex/README.md)。
