# Cursor Rules Adapter

Adapt this into Cursor project rules.

## Suggested Scope

Apply to frontend and UI files, for example:

```text
app/**/*.{ts,tsx,js,jsx,css}
src/**/*.{ts,tsx,js,jsx,css}
components/**/*.{ts,tsx,js,jsx,css}
pages/**/*.{ts,tsx,js,jsx,css}
```

## Rule Content

```md
# Analog Design Standards

Use Analog Design Standards for UI work.

Load Analog Foundation for all UI:

- Use semantic tokens or shared styles instead of one-off colors.
- Preserve the existing stack and component library unless asked to migrate.
- Keep typography, icon language, radius, spacing, density, and motion
  consistent.
- Include loading, empty, filtered-empty, error, success, disabled, permission,
  mobile, desktop, and reduced-motion states where relevant.
- Preserve keyboard access, visible focus, semantic labels, contrast, text fit,
  and responsive behavior.

Use AURORA for CRM, dashboards, workflows, tables, queues, settings, billing,
admin, and operational surfaces. AURORA is dense, scan-first, warm, precise,
operational, and calm.

Use FROST for Home, AI chat, command surfaces, streaming, inline artifacts,
suggestions, and conversational workflows. FROST is composer-first, focused,
atmospheric, and action-oriented.

AURORA and FROST are siblings that share Foundation, not separate design
systems.

Avoid generic SaaS card grids, marketing heroes inside app screens, cards inside
cards, mixed icon systems, decorative effects that hurt clarity, clipped text,
unlabeled icon-only controls, and unrelated redesigns.

For AI write actions, show preview, target, consequence, confirmation, pending
state, result state, and correction or rollback where possible.
```
