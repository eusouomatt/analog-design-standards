# Improve Existing UI

Use this prompt to upgrade an existing screen without broad rewrites.

```text
Use Analog Design Standards to improve this existing UI.

Work in a focused way. Do not rewrite unrelated architecture, routes, data
fetching, or components unless required for the UI improvement.

First provide a short diagnosis:

- Foundation issues: tokens, typography, icons, radius, spacing, density,
  motion, accessibility, or state coverage.
- AURORA fit if this is operational CRM/dashboard/workflow/table/settings UI.
- FROST fit if this is Home/AI chat/command/artifact UI.
- Highest-impact visual and UX problems.

Then make targeted changes that:

- preserve the existing stack and components;
- improve hierarchy and product clarity;
- remove generic SaaS/card-grid patterns where they hurt the workflow;
- add or improve loading, empty, filtered-empty, error, success, disabled,
  permission, mobile, desktop, and reduced-motion states where relevant;
- fix text clipping, overlap, inaccessible icon-only controls, weak focus, and
  contrast issues;
- avoid broad refactors and unrelated redesigns.

For AI write actions, add or preserve preview, target, consequence,
confirmation, pending state, result state, and correction or rollback.

Finish with a concise summary of what changed and what was intentionally left
alone.
```
