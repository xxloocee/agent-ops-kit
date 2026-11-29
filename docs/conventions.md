# Conventions

## Capability IDs

Use lowercase IDs with a type prefix:

- `skill.architecture-review`
- `plugin.my-plugin`
- `mcp.codegraph`
- `workflow.ship`
- `agent.architect`
- `template.adr`

## Status Values

- `candidate`: discovered locally, not yet imported.
- `draft`: imported but still changing.
- `stable`: ready for routine reuse.
- `deprecated`: kept for history, should not be used for new work.

## File Layout

Each imported capability should have a small `README.md` explaining:

- What problem it solves.
- When to use it.
- Required dependencies.
- Inputs and outputs.
- Known risks or trust boundaries.

## Import Strategies

Use one of three strategies:

- `imported`: store the concrete local content because this repository owns the
  adapted behavior.
- `reference`: keep metadata and source information, but do not copy the content.
- `index-only`: track an external solution and a short local note only.

Default to `imported` for customized skills, templates, prompts, role files, and
small personal workflows.

Default to `index-only` for externally maintained skills, agent prompts, plugins,
MCP servers, external workflow frameworks, CLIs, runtime packages, and complete
solution repositories. External skill directories contain only `README.md`:
a short introduction, canonical upstream links, and install/update instructions.
Do not store upstream skill bodies, converted prompts, scripts, data, or assets.

Copying from a local installation or converting a prompt to Codex format does
not establish personal ownership. An intentional personal rewrite may remain
`imported`; record the ownership decision and upstream attribution.

## Skill Categories

Group skills by the situation where they are used:

- `skills/architecture/`: architecture and technical direction.
- `skills/design/`: UI, UX, frontend, visual design, and product experience.
- `skills/engineering/`: code understanding, implementation, and refactoring.
- `skills/qa/`: verification, readiness, testing, and evidence gathering.
- `skills/research/`: web research, external-source collection, and discovery.
- `skills/review/`: code review, PR review, and quality gates.

Prefer adding a new category only after at least two capabilities clearly do not
fit the existing set.

## Secrets

Never commit real secrets. Use `config.example.*` and document required
environment variables by name only.

## Upstream Tracking

For externally maintained capabilities, keep a reference note and record
upstream metadata in the registry:

- `repo`: owner and repository name.
- `url`: repository URL when available.
- `path`: upstream file or directory path.
- `commit`: upstream commit observed during the audit (not an installation pin).
- `last_checked`: date the upstream reference was checked.

Install or update external capabilities through upstream instructions; do not
refresh copies in this repository. For personally owned forks, compare and merge
upstream ideas intentionally without overwriting custom behavior. `last_checked`
records source inspection; it does not claim installation or runtime validation.

## External Solutions

Some repositories are complete solutions rather than standalone skills. Examples
include multi-agent platforms, spec-driven development frameworks, browser QA
systems, and deployment orchestration suites.

Track these as `workflow` capabilities with `import_strategy: "index-only"`:

- Keep a short local note under `workflows/external-solutions/`.
- Record upstream repository, commit, and last checked date in the registry.
- Do not copy the whole upstream repository into this repository.
- Do not split the solution into many local skills unless a specific piece is
  customized and used independently.
- Prefer local adapter notes over vendoring upstream implementation files.
