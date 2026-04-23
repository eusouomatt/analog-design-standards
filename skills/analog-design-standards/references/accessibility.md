# Accessibility

Use this reference when designing, implementing, or reviewing UI behavior.

## Baseline

Every interactive surface needs:

- keyboard access;
- visible focus;
- semantic labels;
- sufficient contrast;
- no color-only meaning;
- reduced-motion support;
- mobile responsive behavior;
- text that fits containers;
- recoverable errors;
- useful screen-reader structure.

## Keyboard And Focus

Users should tab in a logical order, activate controls, open and close menus or
dialogs, escape temporary surfaces, submit forms intentionally, and regain focus
after modal close or route changes.

Never remove focus outlines without replacing them.

## Semantics

Use links for navigation and buttons for actions. Use headings, labels, tables,
and lists according to meaning. Icon-only controls need accessible names.
Decorative icons should be hidden from assistive technology.

## Color

Pair status color with text, icon, or shape. Keep contrast readable in light and
dark modes. Avoid low-contrast text over images, blur, or glass.

## Motion

Respect reduced motion. Disable decorative movement, parallax, and repeated
shimmer when reduced motion is requested. Keep state changes understandable.

## Forms

Forms need labels, connected field errors, required-field clarity, preserved
values after failure, useful post-submit focus, and no placeholder-only labels.

## Modals And Menus

Temporary surfaces should announce purpose, trap focus only when modal, close
predictably, restore focus, and avoid content hidden behind fixed mobile chrome.

## Responsive And Text Fit

Test at 375px and 1440px minimum. Check overlapping UI, clipped labels,
unintended horizontal scroll, bad toolbar wrapping, covered content, unreadable
grids, small touch targets, long names, long words, and translated strings.

Truncation is acceptable only when the full value remains available elsewhere.
