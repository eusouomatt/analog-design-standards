# Principles

Analog Design Standards are a quality bar for product UI. They are meant to help
an engineer or AI agent make decisions that feel coherent, useful, and complete
without copying a specific brand.

## Core Thesis

Design the actual product surface first. A user should land in a real workflow,
not a brochure about the workflow.

The standard favors:

- usable interfaces over decorative presentation;
- clear hierarchy over oversized hero typography;
- stable layouts over clever animation;
- explicit state over hidden magic;
- readable density over empty whitespace;
- durable design tokens over one-off styling;
- accessible interactions over visual-only affordances.

## Product Before Chrome

The first screen should communicate what the product does through the product
itself:

- a dashboard should show live operational structure;
- an editor should show the editing surface;
- an AI app should show the conversation, artifact, or task flow;
- a marketplace should show inventory, filtering, and comparison;
- a landing page should still reveal the product, not only abstract value props.

Marketing copy can support the experience, but it should not replace the
experience.

## Coherence Rules

Every app should define these choices early:

- **Typography voice:** one primary UI family, with hierarchy from size, weight,
  spacing, opacity, and case rather than unrelated font mixing.
- **Icon language:** one icon family or a deliberate icon system, with semantic
  aliases for repeated concepts.
- **Color model:** semantic tokens for background, surface, text, border,
  accent, destructive, muted, success, warning, and chart colors.
- **Density model:** compact for operational tools, more spacious for consumer
  or editorial surfaces, but consistent within each mode.
- **Shape model:** a small radius scale used intentionally across controls,
  cards, dialogs, chips, and inputs.
- **Motion model:** a limited vocabulary for hover, focus, entrance, loading,
  streaming, and major shell transitions.

Do not let each component make these decisions again.

## Adaptation Guide

To adapt the standard to another brand:

1. Keep the interaction rules.
2. Replace the palette with brand-specific semantic tokens.
3. Replace the typography with a single product voice.
4. Replace the icon family, but keep semantic aliases.
5. Adjust radius and density for the audience.
6. Keep accessibility, state, and review gates unchanged.

The aesthetic can change. The quality bar should not.

## Density

Density is not the same as clutter. A dense interface is useful when it lets a
user scan, compare, and act faster.

Use higher density for:

- CRM, finance, analytics, support, admin, and operations tools;
- tables, queues, timelines, and detail sidebars;
- repeated workflows performed daily.

Use more space for:

- onboarding;
- editorial content;
- consumer discovery;
- immersive creative tools;
- moments where one decision needs focus.

Do not apply marketing-page spacing to internal work surfaces.

## State Is Part Of Design

A component is incomplete until these states are considered:

- loading;
- empty;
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

Design reviews should treat missing states as functional defects.

## Anti-Patterns

Avoid:

- generic SaaS card grids that do not match the user's actual workflow;
- huge hero sections inside logged-in product surfaces;
- decorative glass effects that reduce legibility;
- one-off gradients for ordinary controls;
- icon-only controls without labels or accessible names;
- text that overflows buttons, cards, tabs, chips, or counters;
- hover states that resize layout;
- loading spinners where skeletons or progressive content would be clearer;
- empty states that say only "No items yet";
- AI responses with no continuation path.

## Design Review Question

Ask this before approving a screen:

Can a real user understand what changed, what matters, what they can do next,
and what will happen if they act?
