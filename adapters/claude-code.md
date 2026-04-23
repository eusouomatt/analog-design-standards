# Claude Code Adapter

Use this when a project runs in Claude Code.

## Install In A Project

From the repository root:

```bash
mkdir -p .claude/skills
cp -R analog-design-standards/skills/analog-design-standards .claude/skills/
```

Claude Code discovers project skills from `.claude/skills/`.

## First Prompts

```text
/analog-design-standards Design an AURORA dashboard for a CRM pipeline.
```

```text
/analog-design-standards Refactor this Home screen using FROST.
```

```text
/analog-design-standards Audit this screen for Foundation, AURORA/FROST fit,
state coverage, accessibility, and responsive behavior.
```

## Optional `CLAUDE.md` Snippet

Paste this into the project's `CLAUDE.md` if you want always-on project
guidance:

```md
# Design Standard

Use `.claude/skills/analog-design-standards` for UI work.

Default to Analog Foundation for all UI.
Use AURORA for CRM, dashboards, workflows, tables, queues, settings, billing,
admin, and operational surfaces.
Use FROST for Home, AI chat, command surfaces, streaming, inline artifacts, and
conversational workflows.
AURORA and FROST are siblings that share Foundation, not separate design
systems.

Preserve the existing project stack unless asked to migrate.
Design the actual product screen, not a generic landing page.
Include loading, empty, error, success, disabled, permission, mobile, desktop,
and reduced-motion states.
```

## Keep It Short

Do not paste the full docs into `CLAUDE.md`. Install the skill and keep
`CLAUDE.md` as routing guidance.
