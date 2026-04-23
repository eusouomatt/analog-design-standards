# Maintenance

Use this policy when changing Analog Design Standards.

## Source Of Truth

The `docs/` directory is canonical. It contains the human-readable standard and
the complete version of the design rules.

The other directories are delivery formats:

- `skills/analog-design-standards/SKILL.md`: agent entrypoint and reference map.
- `skills/analog-design-standards/references/`: condensed agent references.
- `adapters/`: platform-specific copy-paste instructions.
- `prompts/`: reusable task prompts.

Do not treat adapters, prompts, or skill references as independent standards.
They should summarize `docs/`, not invent conflicting rules.

## Update Order

When changing a design rule:

1. Update the canonical file in `docs/`.
2. Update the matching condensed skill reference.
3. Update affected adapters if the rule is repeated there.
4. Update affected prompts if the rule changes task behavior.
5. Update `README.md` if structure, installation, or routing changes.
6. Validate the skill and run the package checks.

## Mapping

- `docs/foundation.md` syncs to
  `skills/analog-design-standards/references/foundation.md` and any adapter or
  prompt that mentions tokens, primitives, typography, icons, radius, density,
  motion, state coverage, accessibility, or AI action safety.
- `docs/aurora.md` syncs to
  `skills/analog-design-standards/references/aurora.md`, AURORA prompts, and
  adapters that define operational surfaces.
- `docs/frost.md` syncs to
  `skills/analog-design-standards/references/frost.md`, FROST prompts, and
  adapters that define Home, AI chat, command surfaces, artifacts, streaming, or
  suggestions.
- `docs/implementation-recipes.md` syncs to
  `skills/analog-design-standards/references/implementation-recipes.md` and any
  adapter or prompt that gives concrete token, class, layout, or state recipes.
- `docs/examples.md` syncs to
  `skills/analog-design-standards/references/examples.md` and any README or
  adapter text that promises before/after guidance.
- `docs/accessibility.md` syncs to
  `skills/analog-design-standards/references/accessibility.md` and every adapter
  that includes accessibility requirements.
- `docs/ai-app-patterns.md` syncs to
  `skills/analog-design-standards/references/ai-app-patterns.md` and prompts or
  adapters that discuss AI writes, artifacts, streaming, evidence, or failure
  modes.
- `docs/review-checklists.md` syncs to
  `skills/analog-design-standards/references/review-checklists.md` and
  `prompts/audit-ui.md`.

## Drift Rules

Keep these invariant across the package:

- AURORA and FROST are siblings that share Analog Foundation.
- Analog Foundation applies to every UI task.
- AURORA is for operational CRM, dashboard, workflow, table, queue, settings,
  billing, admin, and detail surfaces.
- FROST is for Home, AI chat, command surfaces, streaming, inline artifacts,
  suggestions, and conversational workflows.
- Tailwind and shadcn/Radix-style primitives are Analog's reference stack, not a
  universal requirement.
- Adapters should preserve the user's existing project stack unless migration is
  explicitly requested.
- AI write actions require preview, target, consequence, confirmation, pending
  state, result state, and correction or rollback where possible.

## Validation Checklist

Before publishing a change:

- Run the skill validator on `skills/analog-design-standards`.
- Confirm README links point to existing files.
- Scan for unfinished placeholder markers before publishing.
- Scan for local machine paths, credentials, non-public app routes, and stale
  product-only references.
- Confirm Lovable and Bolt adapters remain concise enough for project knowledge
  fields.
- Confirm adapters and prompts still explain AURORA/FROST selection without
  requiring users to read the full docs.

## Versioning Guidance

Use small, descriptive releases:

- Patch: wording fixes, typo fixes, adapter clarifications.
- Minor: new adapter, new prompt, new checklist, or non-breaking guidance.
- Major: renamed systems, changed taxonomy, removed public files, or changed
  core rules in a way that could alter generated UI substantially.
