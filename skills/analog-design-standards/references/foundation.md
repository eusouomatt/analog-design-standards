# Analog Foundation

Load this reference for every UI task.

Analog Foundation is the shared base underneath AURORA and FROST. It defines the
quality, implementation, and interaction rules that every Analog-style product
surface should inherit.

## Reference Stack

Analog's reference implementation is:

- Tailwind-first styling;
- shadcn/Radix-style accessible primitives;
- semantic CSS variables and utility classes;
- one product typography voice;
- one icon language with semantic aliases;
- compact radius, spacing, and density scales;
- restrained motion tokens;
- UI/UX regression checks.

For other apps, this stack is a reference. Preserve the same separation between
tokens, primitives, patterns, and expressions even if the frontend framework is
different.

## Shared Decisions

Define and enforce:

- semantic tokens for background, surface, text, border, accent, muted,
  destructive, success, warning, focus, and charts;
- typography hierarchy through size, weight, spacing, opacity, case, and tabular
  numerals;
- one icon language with accessible names for icon-only controls;
- a stable radius scale for controls, cards, dialogs, chips, bubbles, and
  artifacts;
- density rules that match the product mode;
- motion that clarifies state and respects reduced motion.

## Surfaces

Use surfaces to clarify hierarchy. Cards should frame repeated items, bounded
tools, previews, or artifacts. Do not turn every page section into a floating
card.

Translucency, blur, glow, and depth must preserve contrast and legibility.

## State Coverage

Consider loading, empty, filtered empty, error, success, disabled, permission,
optimistic update, partial data, offline, long text, localization, mobile,
desktop, and reduced motion.

Missing states are product defects.

## Accessibility

Require keyboard access, visible focus, semantic labels, no color-only meaning,
readable contrast, reduced-motion support, responsive behavior, text fit, and
modal/menu focus management.

## AI Action Safety

Before AI changes data or triggers external effects:

- show preview;
- identify target;
- explain irreversible consequences;
- require confirmation;
- show pending and result states;
- provide correction or rollback where possible.
