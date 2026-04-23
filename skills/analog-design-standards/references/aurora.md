# AURORA

AURORA is the Analog expression for CRM, dashboards, pipelines, tasks, contacts,
tables, queues, detail sidebars, settings, billing, admin, and operational
workflow surfaces.

AURORA is warm, precise, operational, and calm.

## Use AURORA When

The user needs to scan records, compare data, filter and sort, inspect details,
take repeated actions, understand operational status, or configure settings.

## Relationship To Foundation

AURORA shares Analog Foundation with FROST: tokens, typography, icons, radius,
spacing, motion, accessibility, and state coverage. It differs through dense,
scan-first composition.

## Layout Rules

- Keep layouts dense but readable.
- Organize into stable regions.
- Make current context obvious.
- Put primary actions near relevant data.
- Preserve list context when opening details.
- Use cards only for meaningful repeated items or bounded tools.
- Avoid marketing heroes, loose spacing, and decorative card grids.

## Surface Patterns

CRM dashboards should show high-signal metrics, pipeline or queue status, recent
activity, risks, opportunities, owners, stages, and time context.

Pipelines should support stage scanning, item comparison, explicit empty stages,
blocked or overdue states, and fast detail access.

Tasks and queues should support filters, list/detail splits, due dates, priority,
owner, status, bulk or repeated actions, and no layout shift during updates.

Contacts and records should identify the entity, show relationship context,
preserve related links, handle missing data, and support quick edits.

Settings, billing, and admin should be calm, grouped, explicit about save
behavior, careful with danger zones, and clear about permissions or plan limits.

## Operational States

Use layout-preserving skeletons, first-use empty states with primary action,
filtered-empty recovery, retryable errors, permission-denied states, disabled
action reasons, optimistic rollback, stale data indicators, and refresh controls
where relevant.

## Avoid

- dashboard card scatter;
- hidden primary actions;
- tables without empty/error states;
- hover-only critical controls;
- dense layouts without scan hierarchy;
- sidebars that lose list context.
