# AURORA

AURORA is the Analog expression for operational product surfaces: CRM,
dashboards, pipelines, tasks, contacts, tables, queues, detail sidebars,
settings, billing, admin, and repeated workflow tools.

AURORA should feel warm, precise, operational, and calm.

## Relationship To Foundation

AURORA uses the same Analog Foundation as FROST:

- shared semantic tokens;
- shared typography and icon rules;
- shared radius, spacing, and motion scales;
- shared accessibility requirements;
- shared state coverage.

AURORA differs in composition. It is scan-first and work-focused.

## Product Jobs

Use AURORA when the user needs to:

- scan many records;
- compare pipeline, task, account, contact, or billing data;
- filter and sort;
- inspect details without losing place;
- take repeated actions quickly;
- understand operational status;
- configure settings safely.

## Layout Character

AURORA layouts are:

- dense but readable;
- organized into stable regions;
- conservative with decoration;
- clear about current context;
- explicit about primary actions;
- responsive without hiding core work.

Avoid oversized heroes, loose marketing spacing, generic feature-card grids, and
visual effects that make scanning slower.

## CRM Dashboards

CRM dashboards should show operational structure immediately:

- high-signal metrics;
- pipeline or queue status;
- recent activity;
- tasks or follow-ups;
- risk and opportunity indicators;
- clear owner, stage, and time context.

Use cards only when they frame meaningful repeated information or bounded tools.
Do not make the dashboard a decorative grid of unrelated summaries.

## Pipelines

Pipeline surfaces should support:

- stage scanning;
- item comparison;
- drag, move, or status-change affordances where appropriate;
- explicit empty stages;
- clear blocked, overdue, or at-risk states;
- fast access to detail.

Keep stage names, counts, and actions stable under hover and long labels.

## Tasks And Queues

Queues need clarity and speed:

- list/detail split where useful;
- filters that do not erase orientation;
- strong empty and filtered-empty states;
- due dates, priority, owner, and status visible;
- bulk or repeated actions where safe;
- no layout shift when items update.

## Contacts And Records

Record surfaces should:

- identify the entity immediately;
- show status and key relationship context;
- preserve links to related records;
- handle missing data intentionally;
- support quick edits with clear save/cancel behavior;
- show recent activity and next best action when relevant.

## Tables

Use tables for comparison and repeated action.

Standards:

- stable row height;
- consistent column alignment;
- predictable row actions;
- responsive column behavior;
- loading, empty, filtered-empty, and error states;
- keyboard focus and selection states;
- tabular numerals for metrics.

## Detail Sidebars

Detail sidebars preserve list context while enabling fast inspection.

They should include:

- entity title and status;
- key actions;
- grouped fields;
- visible edit states;
- related records;
- activity or history where relevant;
- predictable close behavior and focus restoration.

## Settings, Billing, And Admin

Utility surfaces should be calm:

- grouped by task;
- explicit save behavior;
- deterministic toggles;
- visible danger zones;
- confirmation for irreversible actions;
- concise helper text;
- clear permission and plan limits.

Do not make settings feel like a landing page.

## Operational States

AURORA must cover:

- initial loading with layout-preserving skeletons;
- empty first-use states with primary action;
- filtered-empty states with recovery;
- recoverable errors with retry;
- permission denied;
- disabled actions with reason;
- optimistic updates with rollback;
- stale data and refresh where relevant.

## AURORA Anti-Patterns

Avoid:

- marketing heroes inside logged-in workspaces;
- decorative card grids;
- hidden primary actions;
- tables without empty/error states;
- sidebars that trap users or lose list context;
- hover-only critical controls;
- dense layouts without scan hierarchy.
