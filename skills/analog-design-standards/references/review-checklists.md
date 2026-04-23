# Review Checklists

Use this before finalizing a UI or when asked to audit an interface.

## Product Fit

- The first screen shows the actual product workflow.
- The primary user job is clear.
- The layout matches the product mode.
- Primary and secondary actions are distinct.
- Organization follows user intent.

## Visual System

- Typography is consistent.
- One icon language is used.
- Colors come from semantic tokens or shared styles.
- Spacing, radius, border, and elevation are consistent.
- The palette is not a one-note wash of one hue.
- Cards have a real job.

## State Coverage

- Loading state preserves orientation.
- Empty state explains what is empty, why it matters, and what to do next.
- Filtered-empty state offers recovery.
- Error state gives recovery.
- Disabled state is understandable.
- Success state confirms result.
- Long text and localization are considered.

## Accessibility

- Keyboard navigation works.
- Focus states are visible.
- Icon-only controls have accessible names.
- Color is not the only source of meaning.
- Text contrast is readable.
- Modals and menus handle focus.
- Reduced motion works.
- Mobile touch targets are usable.

## Responsiveness

Check 375px and 1440px minimum:

- no overlap;
- no clipped labels;
- intentional toolbar wrapping or collapse;
- usable tables and lists;
- fixed controls do not cover content;
- product visuals remain inspectable.

## AI UX

- AI surface matches the task.
- Generated output has review/edit path.
- Write actions show preview and confirmation.
- Streaming and loading are clear.
- Suggestions are contextual.
- Evidence appears when output affects decisions.
- Failures provide recovery.
- There is a next step.

## Motion And Feedback

- Motion clarifies state.
- Routine interactions are quick.
- Major transitions are rare.
- Reduced motion works.
- Loading feedback is appropriate.
- Sound or haptics are optional and paired with visual feedback.

## Regression Gates

Where practical, automate checks for hardcoded colors, mixed icon systems,
unlabeled icon-only controls, inline visual styles, accessibility issues,
responsive screenshots, and new UI debt outside an approved baseline.
