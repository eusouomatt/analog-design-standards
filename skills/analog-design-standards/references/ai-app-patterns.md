# AI App Patterns

AI interfaces are workflows with state and consequence.

## Choose The Surface

Use chat for ambiguous, exploratory, conversational tasks.

Use structured controls for repeatable tasks with known inputs, validation, or
high consequence.

Use artifacts when generated output needs inspection, editing, approval,
comparison, or reuse.

Do not make every AI feature a chat box.

## Conversation Flow

Good AI conversations include:

- clear input;
- streaming or pending state;
- partial output when useful;
- evidence when decisions depend on output;
- continuation suggestions;
- explicit actions;
- recovery paths.

Every response should leave a next step unless the workflow is truly complete.

## Artifacts

Use artifacts for drafts, plans, tables, charts, records to create, diffs,
messages, source-backed summaries, and approval workflows.

Artifacts should show:

- title;
- status;
- primary action;
- edit or regenerate controls when relevant;
- source context;
- approval state.

## Write Actions

Before AI changes data, sends messages, deletes records, charges money, or
triggers external effects:

- show a preview;
- identify the target;
- explain irreversible parts;
- require confirmation;
- show pending and result states;
- provide rollback or correction when possible.

Safe quick actions are acceptable only when low-risk, reversible, and obvious.

## Streaming

Use progressive text, skeleton artifacts, inline tool-call status, cancellation,
and final success or failure states. Avoid fake delays.

## Evidence

When output affects decisions, show source links, record references, timestamps,
assumptions, confidence language, or diffs. Do not overstate certainty.

## Failure Modes

Handle no data, permission denied, unavailable tools, timeout, unsafe requests,
conflicting instructions, low-confidence output, and partial completion.

Give recovery paths.

## AI Anti-Patterns

Avoid:

- AI theater;
- chat for deterministic tasks;
- generated content with no edit path;
- write actions without preview;
- claims without evidence;
- endless generic follow-up loops;
- animated ordinary labels;
- vague failure messages.
