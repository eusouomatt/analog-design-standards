# AI App Patterns

AI interfaces are product workflows. Treat generation, suggestions, chat, and
automation as stateful interactions with consequences.

## Choose The Right AI Surface

Use chat when:

- the user needs exploration, refinement, or back-and-forth;
- intent is ambiguous;
- the user benefits from natural language.

Use structured controls when:

- the task is repeatable;
- inputs are known;
- consequences are important;
- validation matters.

Use artifacts when:

- the AI produces something inspectable;
- the user needs to compare, edit, approve, or reuse output;
- plain text would hide structure.

Do not turn every AI feature into a chat box.

## Conversation Flow

Good AI conversations include:

- clear input affordance;
- streaming or pending state;
- partial output where useful;
- citations or evidence when claims affect decisions;
- continuation suggestions;
- explicit actions;
- recovery when the model cannot help.

Every AI response should leave a path forward: a suggestion, a button, a
follow-up question, a preview, or a generated artifact.

## Artifacts

Artifacts are structured outputs rendered near the AI response.

Use artifacts for:

- drafts;
- plans;
- tables;
- charts;
- records to create;
- diffs;
- emails or messages;
- summaries with source links;
- workflows that require approval.

Artifact standards:

- show title, status, and primary action;
- keep content scannable;
- expose edit or regenerate controls when relevant;
- preserve source context;
- make approval state clear;
- avoid oversized decorative cards.

## Write Actions

AI write actions require clear consequence.

Before changing user data, sending messages, charging money, deleting records,
or triggering external effects:

- show a preview;
- explain the target;
- identify irreversible parts;
- require confirmation;
- show pending and result states;
- provide rollback or correction where possible.

Safe quick actions are acceptable only when the effect is low-risk, reversible,
and obvious.

## Suggestions And Continuations

Suggestions should be useful shortcuts, not decoration.

Good suggestions:

- reflect the current context;
- are phrased as actions;
- fit within their container;
- disappear or change when no longer relevant;
- do not crowd the primary input.

Avoid suggestion chips that repeat generic prompts forever.

## Streaming And Loading

Streaming should reduce uncertainty.

Use:

- progressive text for longform generation;
- skeleton artifacts for structured output;
- inline status labels for tool calls;
- clear cancellation when generation is long-running;
- final success or failure state.

Avoid fake typing delays that slow users down without improving clarity.

## Evidence And Trust

When AI output influences decisions, show why it should be trusted.

Use:

- source links;
- record references;
- timestamps;
- confidence language where appropriate;
- explanation of assumptions;
- diffs for proposed changes.

Do not overstate certainty. If the model guessed, the UI should make that clear.

## Failure Modes

AI failures need product handling, not generic apologies.

Handle:

- no relevant data;
- permission denied;
- tool unavailable;
- timeout;
- unsafe or disallowed request;
- conflicting instructions;
- low-confidence result;
- partial completion.

Give a recovery path whenever possible.

## Personalization And Memory

Personalization should be visible and controllable.

Standards:

- tell users when preferences or memory affect output;
- allow correction;
- expose delete or reset controls for persistent memory;
- avoid using sensitive inferences without explicit user intent;
- separate user-provided facts from model guesses.

## AI Anti-Patterns

Avoid:

- AI theater that looks impressive but does not complete work;
- chat as the only interface for deterministic tasks;
- generated content with no edit path;
- write actions without preview;
- claims without evidence;
- endless "How else can I help?" loops;
- animated text for ordinary labels or cached content;
- hiding failures behind vague model language.
