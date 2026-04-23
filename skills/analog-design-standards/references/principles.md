# Principles

Use these rules to anchor design decisions before choosing component details.

## Product First

Design the actual product surface first:

- dashboards show live operational structure;
- editors show the editing surface;
- AI apps show the conversation, artifact, or task flow;
- marketplaces show inventory and comparison;
- landing pages show the product or outcome in the first viewport.

Supporting copy should explain the product, not replace it.

## System Choices

Define and enforce:

- one primary UI typography voice;
- one icon language or semantic icon system;
- semantic colors for background, surface, text, border, accent, muted,
  destructive, success, warning, and charts;
- a density model that matches the audience;
- a radius and elevation scale;
- a small motion vocabulary.

Do not let each component invent these choices again.

## Adaptation

When applying the standard to another brand:

1. Keep the interaction and accessibility rules.
2. Swap the palette through semantic tokens.
3. Swap typography while preserving hierarchy discipline.
4. Swap icon family while preserving semantic aliases.
5. Adjust density and radius for the audience.
6. Keep state coverage unchanged.

The app does not need to look like Analog to meet the standard.

## State Coverage

Treat missing states as defects. Consider:

- loading;
- empty;
- filtered empty;
- error;
- success;
- disabled;
- permission denied;
- optimistic update;
- partial data;
- offline or disconnected;
- long text and localization;
- mobile width;
- reduced motion.

## Anti-Patterns

Avoid:

- generic card grids detached from workflow;
- huge product-surface heroes;
- decorative glass that hurts legibility;
- one-off gradients in ordinary controls;
- mixed icon systems;
- hover states that resize layout;
- clipped or overflowing text;
- dead-end empty states;
- AI responses with no continuation path.
