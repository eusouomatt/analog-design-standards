# Audit UI

Use this prompt for review-only mode.

```text
Use Analog Design Standards to audit this UI. Do not make code changes.

Lead with findings, ordered by severity. For each finding, include the affected
file/component/screen when known, why it matters, and the specific fix.

Evaluate:

- Product fit: does the screen show the actual workflow?
- Foundation: tokens, typography, icon consistency, radius, spacing, density,
  motion, state coverage, accessibility, and responsive behavior.
- AURORA fit for CRM, dashboards, workflows, tables, queues, settings, billing,
  admin, and operational surfaces.
- FROST fit for Home, AI chat, command surfaces, streaming, inline artifacts,
  suggestions, and conversational workflows.
- Hierarchy: primary job, primary action, scanning, grouping, and density.
- Accessibility: keyboard access, focus, labels, contrast, no color-only
  meaning, text fit, and reduced motion.
- Responsiveness: mobile, desktop, wrapping, clipping, fixed controls, and
  layout shifts.
- State coverage: loading, empty, filtered-empty, error, success, disabled,
  permission, optimistic update, long text, and localization.
- AI UX safety if applicable: preview, target, consequence, confirmation,
  pending state, result state, and correction or rollback.

After findings, include open questions or assumptions, then a short summary.
```
