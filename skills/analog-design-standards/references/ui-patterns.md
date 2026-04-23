# UI Patterns

Use these patterns for app screens and product flows.

## App Shell

Provide stable orientation:

- persistent navigation;
- clear current location;
- global actions;
- account, workspace, or organization context when relevant;
- mobile navigation that keeps primary areas reachable.

## Product Modes

Match layout to mode:

- operational: dense dashboards, queues, tables, sidebars, filters;
- immersive: chat, editor, canvas, map, or timeline;
- marketing: product-first introduction for visitors.

Do not force every surface into the same card grid.

## Dashboards

Dashboards need:

- clear title and context;
- primary action near relevant context;
- meaningful grouping;
- data freshness when relevant;
- skeletons matching final layout;
- empty and error states;
- stable chart, row, and card dimensions.

## Tables And Lists

Use tables/lists for scanning, comparison, sorting, filtering, repeated actions,
and opening detail without losing place.

Standards:

- stable row height;
- predictable row actions;
- keyboard focus and selection behavior;
- loading, empty, filtered-empty, and error states;
- responsive column behavior;
- tabular numerals where available.

## Detail Panels

Good detail panels:

- show name, status, and key actions immediately;
- group fields by task;
- support visible save/cancel states;
- preserve related links;
- handle missing fields intentionally;
- restore focus when closed.

## Forms

Forms should:

- label every input;
- validate near fields;
- show pending, success, and failure;
- preserve entered values after recoverable errors;
- make destructive choices distinct;
- avoid multi-column mobile layouts.

## Modals

Use modals for focused interruption. Prefer pages or side panels for complex
workflows.

Good modals:

- have a specific title;
- trap focus while open;
- describe destructive consequences;
- keep footer actions stable;
- restore focus to the trigger;
- avoid mobile scroll traps.

## Cards

Use cards for repeated records, previews, artifacts, or bounded tools.

Avoid cards inside cards, decorative cards with no job, and page sections styled
as floating cards.

## Empty, Loading, And Error

Empty states answer what is empty, why it matters, and what to do next.

Loading should preserve orientation through skeletons, inline pending labels,
progress, optimistic UI, or streaming.

Errors should state the cause when known, preserve work where possible, and offer
retry or recovery.

## Landing Pages

Show the product or outcome in the first viewport. Avoid abstract decoration
when a real product view would be clearer. If a hero is necessary, name the
product, category, or offer in the headline and keep value props in supporting
copy.
