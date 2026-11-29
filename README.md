# agent-ops-kit

Personal capability repository for skills, plugins, MCP servers, workflows,
agent roles, and reusable prompts.

The repository follows a lightweight registry-first architecture:

- `registry/` is the source of truth for what capabilities exist.
- `skills/` stores complete personal skills and README-only external references.
- `plugins/` stores personal plugin packages and plugin notes.
- `mcp/` stores MCP server/client notes and safe example configs.
- `workflows/` stores repeatable multi-step operating procedures.
- `agents/` stores reusable roles, teams, and handoff protocols.
- `templates/` stores reusable documents, prompts, and report shapes.
- `inventory/` stores local discovery results and import candidates.

Do not commit secrets, real tokens, or machine-specific private config.
Use `*.example.*` files for configuration examples.

## Personal Instructions

- [GPT 6.1 Sol concise global instructions](prompts/codex/gpt-6.1-sol/README.md):
  current Codex global defaults, kept as a short personal preference baseline.

## Content Policy

Store concrete content for personally authored or intentionally maintained
custom capabilities:

- `skills/`
- `templates/`
- `prompts/`
- `agents/roles/`
- small personal workflows

Use index-only entries for externally maintained capabilities, including small
skills as well as systems with their own runtime or release lifecycle:

- plugins
- MCP servers
- external workflow frameworks
- complete solution repositories such as gstack or OpenSpec
- external skills and agent prompts, including format-only adaptations

External skill directories contain a brief `README.md` with an introduction,
upstream source, and installation/update instructions. Do not keep a frozen
`SKILL.md`, scripts, datasets, assets, or converted prompt bodies here. Install
from upstream when needed. Checked commits record audit evidence, not version
pins. A genuinely personal rewrite can stay local with explicit ownership and
source attribution.

## Skill Catalog

| Personal skill (complete content) | Purpose |
|---|---|
| [anthropic-animation](skills/design/anthropic-animation/README.md) | Anthropic-inspired editable HTML animation |
| [decision-grill](skills/planning/decision-grill/SKILL.md) | Bounded plan and design questioning |
| [astra-sol-dev](skills/engineering/astra-sol-dev/README.md) | Dedicated Astra/Sol development collaboration |
| [dev-review-collab](skills/engineering/dev-review-collab/README.md) | Development and independent review collaboration |
| [tag-release](skills/engineering/tag-release/README.md) | Tag-based GitHub Releases |

| External reference (introduction + installation) | Purpose |
|---|---|
| [agent-reach](skills/research/agent-reach/README.md) | Read and search external platforms |
| [frontend-design](skills/design/frontend-design/README.md) | Frontend design; Vipul Gupta's implementation |
| [ui-ux-pro-max](skills/design/ui-ux-pro-max/README.md) | Searchable UI/UX design guidance |
| [agency-codebase-onboarding](skills/engineering/agency-codebase-onboarding/README.md) | Codebase exploration |
| [agency-minimal-change-engineer](skills/engineering/agency-minimal-change-engineer/README.md) | Minimal implementation scope |
| [agency-code-review](skills/review/agency-code-review/README.md) | Code review |
| [agency-software-architect-review](skills/architecture/agency-software-architect-review/README.md) | Architecture review |
| [agency-reality-checker](skills/qa/agency-reality-checker/README.md) | Evidence-based readiness checks |

Agency entries retain their catalog IDs; upstream installs Codex custom agents,
not skills under the old local aliases. See each entry for the actual command.
The [2026-11-29 audit](inventory/skill-upstream-audit-2026-11-29.md) records source
verification and changes found.

## Common Commands

```powershell
npm run validate
npm run discover:local
```

`npm run discover:local` scans known local Codex and agent locations and prints
a redacted JSON inventory. It does not copy installed capabilities.

## Import Flow

1. Add a candidate to `registry/capabilities.json`.
2. Choose `imported`, `reference`, or `index-only`.
3. Keep full content only for personal custom capabilities owned locally.
4. For external skills and systems, create a short index note with upstream
   installation and update instructions instead of vendoring.
5. Keep source attribution and license notes when importing third-party content.
6. Run `npm run validate`.
7. Document any non-obvious decision in `docs/adr/`.
