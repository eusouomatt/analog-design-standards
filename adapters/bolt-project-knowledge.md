# Bolt Project Knowledge

Paste the block below into Bolt Project Knowledge.

```md
# Analog Design Standards

Use Analog Design Standards for UI work.

This project should use one shared Foundation and two sibling UI expressions:

- Foundation: semantic styling, accessible primitives, consistent typography,
  one icon language, stable radius, spacing, density, motion, state coverage,
  responsive behavior, and accessibility.
- AURORA: CRM, dashboard, workflow, table, queue, settings, billing, admin, and
  operational surfaces. Use dense, scan-first layouts with clear actions and
  strong loading/empty/error states.
- FROST: Home, AI chat, command surfaces, streaming, inline artifacts,
  suggestions, and conversational workflows. Use composer-first layouts,
  readable frosted shells only when helpful, clear streaming states, and
  action-oriented artifacts.

AURORA and FROST are siblings that share Foundation, not separate design
systems.

Bolt stack guidance:

- Use JSX/React patterns already present in the project.
- Use Tailwind utilities and shadcn/ui-style primitives when the project
  supports them.
- Use the existing icon library, commonly Lucide in Bolt projects, instead of
  installing another icon set.
- Do not install new UI theme packages, animation packages, icon packages, or
  design-system dependencies unless explicitly asked.
- Reuse existing components before creating new ones.

Always:

- Build the actual app screen, not a generic landing placeholder.
- Use AURORA for dashboards, CRM, workflows, tables, queues, settings, billing,
  admin, and operational screens.
- Use FROST for Home, AI chat, command surfaces, streaming, artifacts,
  suggestions, and conversational workflows.
- Include loading, empty, filtered-empty, error, success, disabled, permission,
  mobile, desktop, and reduced-motion states where relevant.
- Keep primary, secondary, destructive, and disabled actions clear.
- Keep text inside buttons, tabs, cards, chips, counters, and toolbars from
  clipping or overlapping.
- Verify the layout works on mobile and desktop.
- For AI write actions, show preview, target, consequence, confirmation,
  pending state, result state, and correction or rollback where possible.

Avoid:

- Cookie-cutter SaaS card grids.
- Oversized marketing heroes inside app/product screens.
- Decorative glass or gradients that hurt readability.
- Cards inside cards.
- Mixed icon styles.
- Hover states that resize layout.
- AI chat with no next action, artifact, suggestion, or edit path.
- Broad unrelated redesigns when asked for a focused change.
```
