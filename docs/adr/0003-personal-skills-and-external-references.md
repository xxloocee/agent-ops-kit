# ADR-0003: Keep Personal Skills And Reference External Skills

## Status

Accepted, 2026-11-29, at the user's request.

## Context

External skills copied from local installations drift from upstream. Size and
text-only packaging do not determine who maintains the capability. A format-only
Codex adaptation still depends on the external author's behavior and lifecycle.

## Decision

- Keep complete content for personal custom skills using the existing layout.
- For external skills, keep a brief README with purpose, canonical source, and
  installation/update instructions. Remove vendored skill bodies and supporting
  scripts, datasets, assets, and generated agent adapters.
- Keep stable registry IDs, switch external entries to `index-only`, and point
  their paths at their READMEs.
- Record audit commits as observations, not installation pins. Use the current
  upstream installer rather than copying the audited snapshot.
- Treat an intentional personal rewrite as locally owned only when that
  ownership is explicit; merely installing locally or changing format is not
  sufficient.

## Migration

Keep `anthropic-animation`, `decision-grill`, `astra-sol-dev`,
`dev-review-collab`, and `tag-release` complete. Convert `agent-reach`,
`frontend-design`, `ui-ux-pro-max`, and the five `agency-*` entries to references.
Agency now supplies its own Codex custom-agent integration; document that
installation format instead of claiming the old aliases are upstream skills.

## Consequences

The repository owns personal behavior and discovery notes. External maintainers
own their skill releases and installation flows. Existing machine installations
are independent of this catalog migration. The audit lives in
[inventory](../../inventory/skill-upstream-audit-2026-11-29.md).
