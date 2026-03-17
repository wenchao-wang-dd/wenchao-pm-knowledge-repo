# Customization Guide

This repo is designed to be adapted. Here's how to make it fit your team's tools and workflow.

---

## Project Tracking: Jira vs Linear vs GitHub Issues

The `eng-task-management` skill (`.claude/skills/eng-task-management/SKILL.md`) syncs Mermaid task diagrams with your project tracker. To configure:

1. Set your instance URL (e.g., `yourcompany.atlassian.net` for Jira, `linear.app` for Linear)
2. Set your transition IDs (e.g., "Done" = transition ID `31` in Jira)
3. Update the JQL or query syntax for finding tickets under an epic

If you use GitHub Issues instead, replace the Jira integration section with label-based status tracking.

## Design Tools: Figma vs Other

Figma links appear in two places:
- `projects/{project}/designs.md` — per-project design specs
- `design/CLAUDE.md` — team-wide design contribution guide

If you use a different tool (Sketch, Adobe XD, Framer), replace Figma references in both locations. The `designs.md` template is tool-agnostic — it focuses on text-based flow descriptions alongside the design tool link.

## Communication: Slack vs Teams vs Discord

Slack channel IDs are used in:
- `team/channels.md` — channel registry
- `config/morning-sync.md` — automation routing

If you use Microsoft Teams or Discord, replace channel IDs with your platform's equivalents. The morning sync skill needs a way to programmatically read messages from channels — ensure your communication tool's MCP or API supports this.

## Adding Custom Meeting Types

To add a new recurring meeting:

1. Create a folder under `meetings/` (e.g., `meetings/sprint-retro/`)
2. Add a `CLAUDE.md` with the meeting's automation workflow (see `meetings/weekly/CLAUDE.md` for the pattern)
3. Add the meeting to `team/rituals.md`
4. Add a row to the "Meeting → File Mapping" table in the root `CLAUDE.md`

## Adding Post-Mortems / Retros

Post-mortems aren't in the default structure, but you can add them:

1. Create `meetings/retros/` with a `_template.md`
2. Template sections: What happened, Timeline, Root cause, What went well, What to improve, Action items
3. Add "retro" as a meeting type in `team/rituals.md`
4. Map it in the root CLAUDE.md meeting table

## Adding Custom Skills

Skills live in `.claude/skills/`. To create one:

1. Create a folder: `.claude/skills/your-skill-name/`
2. Add a `SKILL.md` with YAML frontmatter (`name`, `description`, `alwaysApply`) and the skill's instructions
3. Reference any config files the skill needs (e.g., `config/morning-sync.md`)

## Removing Optional Sections

Not every team needs every section. Here's what's safe to remove:

| Section | Safe to Remove? | Impact |
|---------|----------------|--------|
| `data-science/` | Yes | No other files depend on it |
| `meetings/leadership-forum/` | Yes | Remove the corresponding row from the meeting table in CLAUDE.md |
| `reference-docs/` | Yes | No dependencies |
| `experiments.md` in project template | Yes | Remove from `_template/` if your team doesn't run A/B tests |
| `analytics-spec.md` in project template | Yes | Remove if instrumentation is handled elsewhere |
| `design/` | Not recommended | Projects reference designs.md; keep the contribution guide even if minimal |
| `engineering/` | Not recommended | RFCs and codebase guide are high-value for agents |
