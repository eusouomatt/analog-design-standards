# Codex Adapter

Use this when a project runs in Codex or another Codex-compatible skill runtime.

## Install As A User Skill

Copy the skill folder into the user's skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R analog-design-standards/skills/analog-design-standards \
  "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Use this when you want the standard available across projects.

## Keep It Inside A Repo

For project-local use, keep `analog-design-standards/` in the repo and reference
the skill from the project's agent instructions. If your runtime supports
project skills, copy:

```text
analog-design-standards/skills/analog-design-standards
```

into the project skill location.

## First Prompts

```text
Use $analog-design-standards to improve this dashboard with AURORA.
```

```text
Use $analog-design-standards to design a FROST AI chat surface.
```

```text
Use $analog-design-standards to audit this UI for Foundation, AURORA/FROST fit,
state coverage, accessibility, responsive behavior, and AI action safety.
```

## Project Instruction Snippet

```md
Use `$analog-design-standards` for UI work.

Load Analog Foundation for every UI task.
Use AURORA for operational CRM, dashboard, workflow, table, queue, settings,
billing, and admin surfaces.
Use FROST for Home, AI chat, command surfaces, streaming, inline artifacts, and
conversational workflows.
AURORA and FROST are siblings that share Foundation, not separate design
systems.
Preserve the existing stack unless asked to migrate.
```
