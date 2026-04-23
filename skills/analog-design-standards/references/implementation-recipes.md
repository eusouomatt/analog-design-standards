# Implementation Recipes

Use this when the task needs concrete UI shape.

## Token Starter

Require semantic separation, not exact token names:

- background;
- surface;
- surface hover;
- text primary;
- text secondary;
- muted text;
- border;
- strong border;
- accent;
- accent soft;
- destructive;
- success;
- warning;
- focus;
- chart series.

Tailwind-style examples:

```text
bg-background text-text-primary
bg-surface border border-border
text-text-secondary
bg-accent text-accent-foreground
ring-focus
```

## Shape Starter

Use a compact radius scale:

- small for compact controls;
- medium for inputs, buttons, menus, toolbars;
- large for cards, panels, popovers;
- extra large for dialogs, large panels, chat shells;
- full for avatars, icon buttons, and pills.

## AURORA Layout

Use:

- header with title, context, primary action;
- control row with search, filters, sort, view switch;
- main list/table/board/queue;
- optional detail sidebar;
- loading skeleton, empty state, filtered-empty recovery, error with retry,
  permission denied.

Keep it dense, stable, and scan-first. Avoid marketing heroes.

## FROST Layout

Use:

- viewport shell;
- readable background atmosphere;
- restrained top context;
- centered command or conversation column;
- composer as primary control;
- secondary controls that recede after activation;
- inline artifacts tied to responses.

Use frosted surfaces only when legible. AI artifacts should be inspectable and
action-oriented.

## State Recipe

Cover default, hover, focus, active, disabled, loading, empty, error, success,
permission, long text, mobile, desktop, and reduced motion.

For AI, cover queued, generating, tool call, partial output, artifact ready,
needs confirmation, approved, failed, and canceled.
