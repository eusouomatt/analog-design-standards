# Examples

These examples show the practical difference Analog Design Standards should make
in generated UI.

They are intentionally text-based so they can be used by humans, agents, and
project-knowledge systems without depending on images.

## AURORA CRM Dashboard

Weak output:

- A large welcome hero fills the top of a logged-in CRM.
- Four decorative metric cards use different accent colors with no explanation.
- The pipeline appears below the fold.
- There is no loading, empty, filtered-empty, or error state.
- Row actions only appear on hover.
- Mobile collapses into a stack of cards with clipped labels.

Better AURORA output:

- Header shows workspace, pipeline name, freshness, and primary action.
- A compact control row gives search, filters, sort, and view switch.
- Pipeline/list/table is visible immediately.
- Metrics explain operational status: open pipeline, overdue follow-ups,
  conversion risk, next scheduled action.
- Detail sidebar opens without losing list position.
- Loading skeleton mirrors the table or board.
- Empty states explain whether there is no data or no filtered match.
- Error state preserves filters and offers retry.
- Mobile keeps primary action, search, and critical status visible.

Why it is better:

- The screen is organized around repeated CRM work, not presentation.
- Density helps the user scan and act.
- AURORA keeps the interface calm, precise, and operational.

## FROST AI Home

Weak output:

- A generic "How can I help?" chatbot sits inside a wide dashboard card.
- Starter prompts remain noisy after the user starts chatting.
- The composer is visually weaker than the decoration.
- AI output is plain text with no artifacts or next action.
- Sending an email happens from a generated suggestion with no preview.

Better FROST output:

- The viewport centers one clear composer or command surface.
- Greeting and secondary controls are restrained.
- Starter suggestions recede after activation.
- User and assistant messages are visually distinct and readable.
- Streaming shows queued, generating, tool-call, partial-output, and ready states.
- Generated drafts, records, tables, or plans appear as inline artifacts.
- Every unfinished response leaves a continuation path.
- AI write actions show editable preview, target, consequence, confirmation,
  pending state, result state, and correction or rollback.

Why it is better:

- FROST treats chat as a workflow surface, not a chatbot skin.
- The experience is atmospheric without hiding the user's job.
- AI output becomes inspectable and actionable.

## Mixed FROST To AURORA Flow

Weak output:

- The user asks AI to create follow-up tasks.
- The AI replies with a paragraph saying tasks were created.
- There is no preview, no target list, no link to records, and no way to fix a
  mistake.

Better output:

- FROST conversation shows a proposed task artifact.
- The artifact lists task title, owner, due date, linked contact, linked deal,
  priority, and source reasoning.
- User can edit, approve, regenerate, or cancel.
- After approval, the created tasks appear in an AURORA queue/list with status,
  owner, due date, and retry/error handling.
- Focus returns to the conversation with a next-step suggestion.

Why it is better:

- FROST handles intent, preview, and confirmation.
- AURORA handles durable operational records.
- Foundation keeps tokens, typography, state, and accessibility consistent
  across both surfaces.

## Settings Surface

Weak output:

- Settings are shown as bright marketing cards.
- Dangerous actions sit next to ordinary toggles.
- Save behavior is unclear.
- Permission limits only appear after failure.

Better AURORA output:

- Settings are grouped by task.
- Each row has label, current value, helper text only when useful, and clear edit
  or save behavior.
- Dangerous actions live in a distinct danger zone with confirmation.
- Plan and permission limits are visible before the user acts.
- Loading, saving, success, error, disabled, and permission states are explicit.

Why it is better:

- Settings are utility surfaces.
- AURORA keeps them calm, predictable, and safe.

## Landing Page

Weak output:

- A gradient hero and abstract cards describe the product without showing it.
- The first viewport does not reveal the actual workflow.
- CTA styling is inconsistent with the app.

Better output:

- First viewport shows a real or faithful product surface.
- If the product is operational, show an AURORA workflow preview.
- If the product is AI-first, show a FROST command or artifact preview.
- Copy supports the product visual instead of replacing it.
- CTA, typography, tokens, and motion match the app foundation.

Why it is better:

- The product is the proof.
- The landing page prepares users for the actual app instead of becoming a
  separate design language.
