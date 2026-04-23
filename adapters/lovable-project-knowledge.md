# Lovable Project Knowledge

Paste the block below into Lovable Project Knowledge.

```md
# Analog Design Standards

Use Analog Design Standards for UI work.

Analog has one shared Foundation and two sibling expressions:

- Foundation: shared primitives, semantic tokens, typography, icon consistency,
  radius, spacing, density, motion, state coverage, accessibility, and AI action
  safety.
- AURORA: CRM, dashboards, workflows, tables, queues, settings, billing, admin,
  and operational product surfaces. AURORA should feel warm, precise,
  operational, dense, scannable, and calm.
- FROST: Home, AI chat, command surfaces, streaming, inline artifacts,
  suggestions, frosted shells, and conversational workflows. FROST should feel
  immersive, focused, atmospheric, and action-oriented.

AURORA and FROST are siblings that share Foundation, not separate design
systems.

Use the project's existing stack and components. If the project supports
Tailwind and shadcn/Radix-style primitives, use them as the reference approach.
If the stack is different, preserve it and apply the same Foundation rules.

Always:

- Design the actual product screen, not a generic landing page or placeholder.
- Use existing components and primitives before creating new ones.
- Prefer semantic tokens/shared styles over one-off colors.
- Keep typography, icon style, radius, spacing, density, and motion consistent.
- Include loading, empty, filtered-empty, error, success, disabled, permission,
  mobile, desktop, and reduced-motion states where relevant.
- Make primary, secondary, destructive, and disabled actions visually distinct.
- Keep controls stable under hover, loading, selection, and long labels.
- Use AURORA for operational dashboards, CRM, tables, queues, settings, and
  admin.
- Use FROST for Home, AI chat, command surfaces, streaming, inline artifacts,
  suggestions, and AI workflows.
- For AI write actions, show preview, target, consequence, confirmation,
  pending state, result state, and correction or rollback when possible.
- Preserve accessibility: keyboard access, visible focus, readable contrast,
  semantic labels, no color-only meaning, and responsive text fit.

Avoid:

- Generic SaaS card grids that do not match the workflow.
- Marketing hero pages when building an app screen or tool.
- Cards inside cards or floating cards used as page sections.
- Decorative glass, gradients, or motion that reduce clarity.
- Mixed icon systems.
- Icon-only controls without accessible names.
- Text overflow in buttons, tabs, chips, counters, cards, or toolbars.
- Loading spinners where skeletons, streamed output, or inline status would be
  clearer.
- AI chat with no artifact, action, suggestion, or continuation path.
- Treating AURORA and FROST as unrelated design systems.
```
