# Analog Foundation

Analog Foundation is the shared base underneath AURORA and FROST. It defines the
quality, implementation, and interaction rules that every Analog-style product
surface should inherit.

AURORA and FROST express the foundation differently. They should not fork their
own typography, token, motion, accessibility, or state logic.

## Portable Rule

Build on a small set of durable primitives:

- semantic styles instead of screen-specific color decisions;
- accessible component primitives instead of one-off controls;
- consistent typography, icon, radius, spacing, and motion rules;
- complete product states;
- responsive and accessible behavior by default.

The implementation stack can change. The foundation should not.

## Analog Reference Stack

Analog's reference implementation is:

- Tailwind-first styling;
- shadcn/Radix-style primitives for accessible controls;
- semantic CSS variables and utility classes for colors and surfaces;
- a single product typography voice;
- one icon language with semantic aliases for repeated concepts;
- compact radius, spacing, and density scales;
- restrained motion tokens;
- regression checks for new UI/UX debt.

For public adopters, treat this as a proven implementation model. If another
framework is used, preserve the same separation between tokens, primitives,
patterns, and product expressions.

## Token Model

Use semantic tokens before component-specific styling.

Minimum token groups:

- background;
- surface;
- text;
- border;
- accent or brand;
- muted;
- destructive;
- success;
- warning;
- focus;
- chart and data visualization colors.

Avoid hardcoded colors inside reusable UI. Exceptions should be local,
intentional, and documented.

## Typography

Use one product typography voice. Hierarchy should come from:

- size;
- weight;
- spacing;
- opacity;
- case;
- tabular numerals for metrics, counts, money, and time.

Do not patch weak hierarchy by mixing unrelated font families. Analog's own
reference uses a mono-first voice, but adopters can choose a different family if
they preserve consistency and readability.

## Icons

Choose one icon language and enforce it.

Rules:

- define semantic aliases for repeated concepts;
- keep icon sizes predictable;
- use icons inside controls only when they clarify recognition or save space;
- provide accessible names for icon-only controls;
- do not mix icon sets casually.

## Radius, Shape, And Density

Define a compact shape scale for:

- buttons;
- inputs;
- menus;
- cards;
- dialogs;
- chips;
- chat bubbles;
- artifact shells.

Density should match product mode:

- AURORA uses dense, scannable, operational layouts.
- FROST uses focused, immersive, centered composition.

Both still inherit the same radius discipline and text-fit requirements.

## Surfaces And Elevation

Use surfaces to clarify hierarchy, not to decorate pages.

Foundation rules:

- page sections should not become floating cards by default;
- cards should frame repeated items, bounded tools, previews, or artifacts;
- elevation should be subtle and consistent;
- translucent or frosted surfaces must preserve contrast and legibility;
- hover states should not resize or shift layout.

## Motion

Use a small motion vocabulary:

- fast feedback for hover, press, and focus;
- short transitions for menus, popovers, and local state changes;
- rare, calm shell transitions for major mode changes;
- reduced-motion support for every animated pattern.

Motion should clarify state or spatial relationship. Decorative motion is not a
foundation primitive.

## State Coverage

Every surface should account for:

- loading;
- empty;
- filtered empty;
- error;
- success;
- disabled;
- permission denied;
- optimistic update;
- partial data;
- offline or disconnected;
- long text and localization;
- mobile width;
- desktop width;
- reduced motion.

Missing states are product defects.

## Accessibility

Foundation accessibility requirements:

- keyboard operability;
- visible focus states;
- semantic labels;
- no color-only meaning;
- readable contrast;
- reduced-motion support;
- responsive behavior down to small mobile widths;
- no text overlap or clipped controls;
- modal and menu focus management.

Accessibility is shared by AURORA and FROST. It is not a theme detail.

## AI Action Safety

When AI can change data or trigger an external effect:

- show a preview;
- identify the target;
- explain irreversible consequences;
- require confirmation;
- show pending and result states;
- provide correction or rollback when possible.

This rule applies most visibly in FROST, but AURORA surfaces with AI guidance or
automation inherit it too.
