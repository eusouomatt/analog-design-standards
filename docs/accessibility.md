# Accessibility

Accessibility is part of the product contract. It should be designed with the
same seriousness as layout, color, and state.

## Baseline Requirements

Every interactive surface should provide:

- keyboard access;
- visible focus states;
- semantic labels;
- sufficient text contrast;
- no color-only meaning;
- reduced-motion support;
- responsive layout down to small mobile widths;
- text that fits in its container;
- recoverable errors;
- sensible screen-reader structure.

## Keyboard

Users should be able to:

- tab through controls in a logical order;
- activate buttons and links with keyboard;
- open and close menus, popovers, and dialogs;
- escape temporary surfaces;
- submit forms intentionally;
- recover focus after a modal closes or a route changes.

Do not create hover-only actions that keyboard users cannot reach.

## Focus

Focus states should be visible against the current background.

Standards:

- never remove focus outlines without replacing them;
- keep focus rings outside controls when possible;
- make focused destructive actions clear;
- avoid focus moving unexpectedly after background updates;
- restore focus after dialogs, drawers, and command palettes close.

## Semantics

Use the element that matches the action:

- links navigate;
- buttons perform actions;
- headings define structure;
- labels name inputs;
- tables represent tabular data;
- lists group repeated items.

Icon-only controls need accessible names. Decorative icons should be hidden from
assistive technology.

## Color And Contrast

Color should support meaning, not carry it alone.

Standards:

- pair status color with label, icon, or shape;
- keep text contrast readable in light and dark modes;
- test disabled states for legibility;
- avoid low-contrast text over images or glass surfaces;
- provide chart labels, legends, or direct annotations.

## Motion

Respect reduced-motion preferences.

When reduced motion is requested:

- remove non-essential entrance animation;
- replace large movement with opacity or instant state changes;
- keep loading feedback visible without shimmer-only dependence;
- avoid parallax and background travel.

Motion must never be required to understand state.

## Forms And Errors

Accessible forms:

- have explicit labels;
- connect errors to fields;
- describe required fields;
- preserve entered values after failure;
- move focus to useful recovery points after submit failures;
- avoid placeholder-only labels.

Error text should explain what to fix and where.

## Modals, Popovers, And Menus

Temporary surfaces should:

- announce their purpose;
- trap focus when modal;
- not trap focus when non-modal;
- close predictably;
- support escape where appropriate;
- restore focus to the trigger;
- avoid content hidden behind fixed mobile chrome.

## Responsive Behavior

Test at minimum:

- 375px mobile width;
- a common tablet or narrow desktop width;
- 1440px desktop width.

Look for:

- overlapping text;
- clipped buttons;
- horizontal scroll where it was not intended;
- toolbars that wrap badly;
- fixed footers covering content;
- cards or grids that become unreadable;
- touch targets that are too small.

## Text Fit And Localization

Text must fit real containers.

Standards:

- design for longer labels;
- allow wrapping where it preserves clarity;
- use min/max constraints for buttons, tabs, counters, chips, and tiles;
- avoid viewport-based font scaling;
- test generated copy, user names, long words, and translated strings.

Truncation is acceptable only when the full value remains available through
title, tooltip, expansion, or detail view.
