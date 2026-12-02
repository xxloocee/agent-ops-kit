# Skill 来源与更新核对 · 2026-11-29

本次检查全部 13 个已收录 skill 的来源、可用上游内容和安装说明。
只核对源文件与文档，没有执行 skill 工作流、安装运行依赖或更新机器上的 skill。
本报告记录检查时的证据；安装说明跟随上游，不固定本报告中的提交版本。

## 结果

| Skill | 来源与比较结果 | 收录方式 |
|---|---|---|
| anthropic-animation | 现有记录为个人本地维护，无独立外部上游；已安装全局副本与仓库文件一致 | 保留完整内容 |
| decision-grill | `local:user-authored`，有明确的个人重写、范围控制与停止规则；无外部版本可直接比较 | 保留完整内容 |
| astra-sol-dev | 现有记录为个人本地维护，模型角色分工明确；无独立外部上游 | 保留完整内容 |
| dev-review-collab | 现有记录为个人本地维护；已安装全局副本与仓库文件一致 | 保留完整内容 |
| tag-release | 现有记录为个人本地维护；已安装全局副本与仓库文件一致 | 保留完整内容 |
| agency-codebase-onboarding | 相对于 registry 原记录的上游基线，对应源文件未变 | 改为外部引用 |
| agency-code-review | 相对于同一上游基线，对应源文件未变 | 改为外部引用 |
| agency-minimal-change-engineer | 相对于同一上游基线，对应源文件未变 | 改为外部引用 |
| agency-reality-checker | 上游新增 13 行：证据标准、交叉核对和默认怀疑规则 | 改为外部引用 |
| agency-software-architect-review | 上游新增 34 行、删除 3 行：领域建模、分层/六边形/洋葱架构和依赖方向 | 改为外部引用 |
| frontend-design | 找回准确来源 Vipul Gupta；原收录的 7 个文件（含 MIT LICENSE）与当前上游全部逐字节一致 | 改为外部引用 |
| ui-ux-pro-max | 已有明显更新：主 skill 内容、脚本与数据均有差异；描述从 50 种风格、21 配色、50 字体组合、9 技术栈扩展到 80 可搜索风格（51 active）、194 产品配色/推理档案、74 字体组合、23 技术栈 | 改为外部引用 |
| agent-reach | 已有大幅更新：统一 CLI、MCP 路由、只读范围、会话管理、错误协议和参考文档；当前源码声明版本 1.6.1 | 改为外部引用 |

共 5 个个人完整 skill、8 个外部引用。8 个外部条目中，4 个发现内容更新，
4 个对应内容未变。对于没有外部上游的个人 skill，不把“无法比较”写成“无更新”。

## 比较证据

### Agency Agents

- 上游：[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)。
- 原 registry 基线：`783f6a72bfd7f3135700ac273c619d92821b419a`。
- 检查时 HEAD：`8ae6164602c95ca78828b148b9052460ee426885`。
- 直接比较两个提交的以下源文件，而非仅以整个仓库 HEAD 变化判断 skill 更新：
  - `engineering/engineering-codebase-onboarding-engineer.md`
  - `engineering/engineering-code-reviewer.md`
  - `engineering/engineering-minimal-change-engineer.md`
  - `testing/testing-reality-checker.md`
  - `engineering/engineering-software-architect.md`
- 旧副本标记为“adapted for Codex skill format”，没有明确的个人行为所有权记录，
  因而按外部引用处理。上游现有 Codex 安装脚本生成 `~/.codex/agents/*.toml`，
  各 README 标明真实 agent 名称和安装方式，保留历史 catalog ID 以便检索。

### Frontend Design

- 准确来源：[vipulgupta2048/codex-skills](https://github.com/vipulgupta2048/codex-skills)。
- 检查时 HEAD：`cd9f49a17c673b2f5818ba022dff2bfea29a7c9f`。
- 上游目录：`skills/frontend-design/`。
- `SKILL.md`、`LICENSE`、2 份 reference、3 个 vanilla starter 文件均一致。
- 没有替换成 Anthropic 或其他作者的同名 skill。补齐了原 registry 缺失的来源。

### UI/UX Pro Max

- 上游：[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)。
- 检查时 HEAD：`968fb3156775cd86f2b2be8652fa25971b9ecacd`。
- 原副本没有记录上游提交，不能给出精确的版本间变更历史。
- 比较原 23 个文件与当前 `src/ui-ux-pro-max/` 规范目录：共有文件中 21 个有差异，
  当前目录另有 86 个原副本没有的文件，2 个原文件不在该规范目录中。
  当前主 skill 另外对照 `.claude/skills/ui-ux-pro-max/SKILL.md`；这些数字包含
  上游目录组织变化，不等价于新增功能数量。
- 核对了 CLI README、命令实现和 Codex 模板；使用上游推荐的
  `ui-ux-pro-max-cli` / `uipro` 安装与更新，不再维护本地 CSV 和脚本快照。

### Agent Reach

- 上游：[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)。
- 检查时 HEAD：`8d9ecc1f5521fe7d223cde782aaa4005695e2671`。
- 原副本 314 行；当前中文模板 106 行，另有英文版和 3 份参考文档。
- 原副本未记录上游提交，比较的是收录内容与当前源码，而非确定的两个发布版本。
- 当前原始模板保留 `{{VERSION}}` 和 `{{CHANNEL_TABLE}}`；源码
  `agent_reach/runtime/manage.py` 的 `render_skill` 会替换它们。
  README 同时区分仅添加 skill 和通过 `uv` + `agent-reach setup` 完整安装。

## 维护约定

外部条目只保留简要介绍、准确来源及安装/更新方法，不保留 `SKILL.md`、
完整角色提示词、脚本、数据、素材或生成的适配文件。后续核对更新的是索引
信息和上游安装方法；个人自定义 skill 继续在仓库维护完整内容。

已有机器安装与本仓库目录独立；本次迁移没有修改已安装的 Codex 全局 skill。

## 2026-11-30 本机安装复核

按用户要求，再次检查 `frontend-design` 与 `agency-code-review`：

- 通过 `git ls-remote ... HEAD` 重新查询两个上游，提交仍分别为
  `cd9f49a17c673b2f5818ba022dff2bfea29a7c9f` 和
  `8ae6164602c95ca78828b148b9052460ee426885`，与前次检查一致。
- 本机 `frontend-design` 的全部 7 个文件与已核对的上游逐字节一致。
- 本机 `agency-code-review` 的 `SKILL.md` 和 `agents/openai.yaml` 与原收录适配一致；
  对应上游 `engineering/engineering-code-reviewer.md` 自原比较基线以来未变。
  本机 skill 适配与上游 Codex custom agent 是不同安装格式，不能声称二者文件相同。
- 两者均没有需要同步的新内容，因此没有覆盖本机文件或新增重复的 custom agent。
- 项目中的两个目录均仅有 `README.md`；补充更新方式和格式差异，更新 registry
  的 `last_checked`，未重新固化任何外部正文、脚本或资产。

本次仅比较来源与文件，没有运行 skill 工作流或测试。

## 2026-11-30 Agency Code Review 格式迁移

用户进一步明确要求更新本机安装格式，已完成以下迁移：

- 再次查询上游 HEAD，仍为 `8ae6164602c95ca78828b148b9052460ee426885`。
- 使用上游 `scripts/convert.sh --tool codex --out <工作区产出目录>` 生成 Codex 格式，
  只将其中的 `code-reviewer.toml` 安装到本机 `~/.codex/agents/`。
- 文件包含上游生成的 `name`、`description`、`developer_instructions`；
  实际名称为 `Code Reviewer`，完整指令正文与上游源文件一致。
- 原 `~/.codex/skills/agency-code-review/` 已整体移至工作区 `output` 下的迁移备份，
  不再留在全局技能搜索目录；备份内容与原文件哈希一致。
- 收录仓库只更新简介、上游安装/更新索引和旧格式迁移说明，未存入生成的 TOML、
  旧 skill 正文或上游角色正文。历史 `skill.agency-code-review` 索引 ID 保留。

已核对生成字段、正文、安装文件和备份完整性；没有执行 agent 审查流程或测试。
