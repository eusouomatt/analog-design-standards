# UI Patterns

These patterns define reusable product behavior. They are framework-neutral and
can be implemented with any component library.

## App Shells

A good app shell gives users stable orientation:

- persistent navigation that reflects the product's information architecture;
- clear current location;
- predictable global actions;
- visible account, workspace, or organization context when relevant;
- responsive behavior that preserves access to primary navigation on mobile.

Avoid hiding core product navigation behind decorative layouts.

## Product Modes

Many apps need more than one interface mode.

- **Operational mode:** dense dashboards, queues, tables, sidebars, filters, and
  fast repeated actions.
- **Immersive mode:** focused chat, editor, canvas, map, timeline, or creative
  surface.
- **Marketing mode:** product-first introduction for visitors.

Do not force every mode into the same card-and-grid grammar. Define the mode,
then apply the right density, motion, and layout rules.

## Dashboards

Dashboards should help users scan, compare, and act.

Required qualities:

- clear page title and context;
- primary action near the relevant context;
- meaningful grouping, not decorative card scatter;
- data freshness or last-updated cues where needed;
- skeletons that mirror the final layout;
- explicit empty and error states;
- stable row, chart, and card dimensions.

Avoid using dashboard cards as a default substitute for workflow design.

## Tables And Lists

Tables and lists are work surfaces, not decoration.

Use them when users need to:

- scan many records;
- compare values;
- sort, filter, or search;
- take repeated actions;
- open detail without losing place.

Standards:

- preserve stable row height;
- keep row actions predictable;
- provide keyboard focus and selection behavior;
- expose loading, empty, filtered-empty, and error states;
- keep columns readable at narrow widths through responsive hiding, stacking, or
  horizontal overflow with clear affordances;
- use tabular numerals for money, counts, and metrics where available.

## Detail Panels

Use detail panels or sidebars when users need fast inspection without losing
list context.

Good detail panels:

- show the entity name, status, and key actions immediately;
- group fields by task, not database order;
- support fast edits with visible save/cancel states;
- preserve links to related entities;
- handle missing fields intentionally;
- close predictably and restore focus.

## Forms

Forms should make consequence and recovery obvious.

Standards:

- label every input;
- show helper text only when it reduces ambiguity;
- validate close to the field;
- keep destructive choices visually distinct;
- disable submit only when the reason is obvious, or show the reason;
- show pending, success, and failure states;
- preserve entered values after recoverable errors;
- avoid multi-column layouts on narrow screens.

## Modals And Dialogs

Use modals for focused interruption, not for every workflow.

Good modals:

- have a specific title;
- describe consequences before destructive actions;
- trap focus while open;
- close on explicit cancel and appropriate escape behavior;
- restore focus to the triggering control;
- keep footer actions stable;
- avoid scroll traps on mobile.

Prefer full pages or side panels for complex creation and editing flows.

## Cards

Cards are useful for repeated items or bounded tools. They are not a universal
page-section wrapper.

Use cards for:

- repeated records;
- compact artifacts;
- previews;
- contained controls;
- modal-like local tools.

Avoid:

- cards inside cards;
- floating page sections styled as cards;
- decorative cards with no unique job;
- hover effects that shift nearby content.

## Empty States

Every empty state should answer:

- what is empty;
- why it matters;
- what the user can do next.

Examples:

- Weak: "No tasks yet."
- Strong: "No tasks match these filters. Clear filters or create a task."

For first-use empty states, include a primary action. For filtered empty states,
include filter recovery.

## Loading States

Use the least disruptive loading state that preserves orientation:

- skeletons for data surfaces;
- inline pending labels for button actions;
- optimistic UI when rollback is safe and understandable;
- progress indicators for long-running tasks;
- streamed partial output for AI generation.

Avoid centered spinners on otherwise blank pages unless the user has no useful
context yet.

## Error States

Errors should be specific, recoverable, and placed near the failed task.

Include:

- plain-language cause when known;
- retry or recovery action;
- preserved user input where possible;
- support or diagnostic path for unrecoverable failures.

Do not blame the user for system failures.

## Landing Pages

Landing pages should show the product or outcome in the first viewport.

Standards:

- make the product, object, or offer the first signal;
- avoid generic abstract hero art when a real product view would be clearer;
- keep the primary product visual inspectable;
- reveal a hint of the next section on common viewport sizes;
- do not use a landing page when the user asked for an app or tool.

When a hero is necessary, the headline should name the product, category, or
offer. Put value propositions in supporting copy.

## Settings

Settings should be calm and predictable:

- grouped by user intent;
- clear save behavior;
- deterministic toggles;
- concise helper text;
- visible danger zones;
- confirmation for irreversible actions.

Avoid making settings feel like a marketing surface.
