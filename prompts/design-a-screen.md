# Design A Screen

Use this prompt to generate a new product screen from scratch.

```text
Use Analog Design Standards to design this screen: [describe screen].

First identify the correct system:

- Apply Analog Foundation to all UI.
- Use AURORA if this is CRM, dashboard, workflow, table, queue, settings,
  billing, admin, or operational UI.
- Use FROST if this is Home, AI chat, command, streaming, artifact, suggestion,
  or conversational UI.
- Use both only if the screen crosses from AI chat into operational records.

Design the actual product screen, not a generic landing page or placeholder.
Use the project's existing stack, components, tokens, icon library, and styling
patterns unless I explicitly ask for a migration.

Include:

- primary user job and hierarchy;
- real controls and realistic data structure;
- loading, empty, filtered-empty, error, success, disabled, permission, mobile,
  desktop, and reduced-motion states where relevant;
- accessible labels, visible focus, keyboard behavior, readable contrast, and
  text fit;
- stable dimensions so hover, loading, long labels, counters, and generated text
  do not shift layout.

If this includes AI writes or external effects, include preview, target,
consequence, confirmation, pending state, result state, and correction or
rollback.

Before finalizing, verify responsive behavior at mobile and desktop widths.
```
