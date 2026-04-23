# AGENTS.md Snippet

Paste this into a root `AGENTS.md` file or merge it into an existing agent
instruction file.

```md
## Design Standard

Use Analog Design Standards for UI work.

- Load Analog Foundation for all UI.
- Use AURORA for operational product surfaces: CRM, dashboards, workflows,
  tables, queues, settings, billing, admin, and detail views.
- Use FROST for Home, AI chat, command surfaces, streaming, inline artifacts,
  suggestions, and conversational workflows.
- AURORA and FROST are siblings that share Foundation, not separate design
  systems.
- Preserve the existing project stack unless asked to migrate.
- Use existing components and primitives before creating new ones.
- Do not create generic SaaS card grids.
- Do not use marketing hero layouts when building app/product screens.
- Include loading, empty, filtered-empty, error, success, disabled, permission,
  mobile, desktop, and reduced-motion states where relevant.
- Preserve accessibility: keyboard access, visible focus, semantic labels,
  contrast, no color-only meaning, responsive behavior, and text fit.
- For AI write actions, show preview, target, consequence, confirmation,
  pending state, result state, and correction or rollback where possible.
```
