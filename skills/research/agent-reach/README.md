# Agent Reach

只读搜索和读取外部平台内容，包括帖子、评论、视频字幕、行情和职位。
来源：[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)。

仅添加 skill 到 Codex 全局：

```bash
npx skills add https://github.com/Panniantong/Agent-Reach --skill agent-reach --global --agent codex
```

完整安装（需要 `uv`；同时安装运行程序、默认渠道并生成 skill）：

```bash
uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip
agent-reach setup
```

更新完整安装：`agent-reach update`。安装器会填充原始 skill 模板中的版本和渠道表。
仅添加 skill 不会安装平台依赖。安装、升级旧版及渠道配置以[上游安装指南](https://github.com/Panniantong/Agent-Reach/blob/main/docs/install.md)为准。
