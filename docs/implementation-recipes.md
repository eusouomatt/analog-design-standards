# Implementation Recipes

Use these recipes when a standard needs to become concrete UI. They are
framework-aware but still portable.

Analog's reference stack is Tailwind-first with shadcn/Radix-style primitives.
If a project uses another stack, preserve the same token, primitive, state, and
layout structure with that stack's tools.

## Token Starter

Define semantic tokens before writing component styles.

Minimum token map:

```text
background: app canvas and page backgrounds
surface: cards, panels, dialogs, sidebars, menus
surface-hover: interactive elevated hover states
text-primary: main readable text
text-secondary: supporting labels and metadata
text-muted: low-emphasis helper text
border: default separators and outlines
border-strong: focused or emphasized separators
accent: brand action, active state, selected state
accent-soft: subtle brand tint
destructive: destructive actions and errors
success: positive status
warning: caution, overdue, risk
focus: keyboard focus ring
chart-1..chart-n: data visualization series
```

Tailwind-style examples:

```text
bg-background text-text-primary
bg-surface border border-border
text-text-secondary
bg-accent text-accent-foreground
ring-focus
```

Do not require these exact token names in every project. Require the semantic
separation.

## Radius And Shape Starter

Use a small radius scale:

```text
sm: compact controls, table row affordances
md: inputs, buttons, menus, toolbars
lg: cards, panels, popovers
xl: dialogs, large panels, chat shells
full: avatars, icon buttons, pills
```

Keep repeated controls on the same radius. Avoid mixing sharp cards with highly
rounded controls unless the contrast is intentional.

## AURORA Layout Recipe

Use for CRM, dashboard, workflow, table, queue, settings, billing, admin, and
detail surfaces.

```text
Page
  Header: title, context, primary action
  Control row: search, filters, sort, view switch, secondary actions
  Main region:
    List/table/board/queue
    Optional detail sidebar
  State layer:
    loading skeleton
    empty state
    filtered-empty recovery
    error with retry
    permission denied
```

Tailwind-style layout shape:

```text
min-h-screen bg-background text-text-primary
mx-auto flex w-full max-w-screen-2xl flex-col gap-4 px-4 py-4
grid min-h-0 flex-1 grid-cols-1 gap-4 lg:grid-cols-[minmax(0,1fr)_360px]
rounded-lg border border-border bg-surface
```

Use dense spacing, stable row heights, tabular numerals, and visible scan
anchors. Do not insert marketing hero sections into operational routes.

## FROST Layout Recipe

Use for Home, AI chat, command surfaces, streaming, inline artifacts,
suggestions, and conversational workflows.

```text
Viewport shell
  Background atmosphere with readability overlay
  Top context: restrained greeting or mode
  Center column: conversation or command surface
  Composer: primary control
  Utility rail: secondary controls that recede after activation
  Inline artifacts: compact outputs tied to responses
```

Tailwind-style layout shape:

```text
min-h-screen overflow-hidden bg-background text-text-primary
relative mx-auto flex min-h-screen w-full max-w-lg flex-col
rounded-2xl border border-white/10 bg-white/[0.06] backdrop-blur-xl
```

Use frosted surfaces only when they preserve contrast. The composer is the
primary control. Generated artifacts should be inspectable and action-oriented,
not decorative cards.

## Component State Recipe

For every meaningful component, define:

```text
default
hover
focus
active
disabled
loading
empty
error
success
permission denied
long text
mobile
reduced motion
```

For data surfaces, also define:

```text
initial loading
refreshing existing data
filtered empty
partial data
stale data
optimistic update
rollback on failure
```

For AI surfaces, also define:

```text
queued
generating
tool call in progress
partial output
artifact ready
needs confirmation
approved
failed
canceled
```

## Review Gate Recipe

Before accepting generated UI, ask:

1. Does the screen show the real product job?
2. Did it choose AURORA, FROST, or both correctly?
3. Does it reuse the existing project stack and primitives?
4. Are tokens and shared styles used instead of random colors?
5. Are state, accessibility, and responsive behavior covered?
6. Does any AI write action require preview and confirmation?
7. Is there any generic card grid, marketing hero, clipped text, or decorative
   effect that hurts clarity?
