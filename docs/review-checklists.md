# Review Checklists

Use these checklists as gates before shipping a product interface or accepting
AI-generated UI.

## Product Fit

- Does the first screen show the actual product workflow?
- Is the primary user job clear within a few seconds?
- Does the layout match the product mode: operational, immersive, or marketing?
- Are primary and secondary actions visually distinct?
- Is the page organized around user intent rather than implementation details?

## Visual System

- Is typography consistent?
- Is one icon language used?
- Are semantic color tokens or equivalent shared styles used?
- Are spacing, radius, border, and elevation choices consistent?
- Does the palette avoid becoming a one-note wash of a single hue?
- Are cards used only for repeated items, framed tools, or bounded previews?

## State Coverage

- Loading state exists and preserves orientation.
- Empty state explains what is empty, why it matters, and what to do next.
- Filtered-empty state offers recovery.
- Error state gives a useful recovery path.
- Disabled state is understandable.
- Success state confirms the result.
- Long text and localization have been considered.

## Accessibility

- Keyboard navigation works.
- Focus states are visible.
- Icon-only controls have accessible names.
- Color is not the only source of meaning.
- Text contrast is readable.
- Modals and menus handle focus correctly.
- Reduced motion is respected.
- Mobile touch targets are usable.

## Responsiveness

Check at 375px and 1440px minimum.

- No overlapping UI.
- No clipped labels in buttons, tabs, counters, or chips.
- Toolbars wrap or collapse intentionally.
- Tables and lists remain usable.
- Fixed controls do not cover content.
- Product visuals remain inspectable.

## AI UX

- The AI surface matches the task.
- Generated output has a review path.
- Write actions show preview and require confirmation.
- Streaming and loading states are clear.
- Suggestions are contextual and useful.
- Evidence is shown when output affects decisions.
- Failures provide recovery.
- The response leaves a next step.

## Motion And Feedback

- Motion clarifies state or spatial change.
- Routine interactions are quick.
- Major transitions are rare and deliberate.
- Reduced motion works.
- Loading feedback is appropriate.
- Sound or haptics, if present, are optional and paired with visual feedback.

## Pass/Fail Examples

Fail:

- A dashboard uses twelve decorative cards but no clear workflow.
- A table has no empty, loading, or error state.
- A button changes width on hover.
- An AI response proposes sending an email without preview.
- A landing page uses abstract shapes but never shows the product.
- A mobile toolbar clips the primary action label.

Pass:

- A queue page keeps filters, list, detail, loading, empty, and error states
  stable.
- A create flow shows field errors, pending submit, success, and recovery.
- An AI draft appears as an editable artifact with approve, edit, and regenerate
  actions.
- A landing page shows the product in the first viewport and uses copy as
  support.

## Regression Gates

For teams with CI, add automated checks where practical:

- scan for hardcoded colors outside token definitions;
- scan for forbidden icon libraries or mixed icon systems;
- flag inline visual styles that should be tokens;
- detect unlabeled icon-only buttons;
- run accessibility tests for critical routes;
- run screenshot checks for important responsive widths;
- keep a baseline for existing debt and fail only on new regressions.

Automation should support review. It should not replace human judgment.
