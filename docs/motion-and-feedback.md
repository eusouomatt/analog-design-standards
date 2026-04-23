# Motion And Feedback

Motion and feedback should clarify state, guide attention, and make the product
feel responsive. They should not compete with the user's work.

## Motion Principles

Use motion to:

- confirm interaction;
- preserve spatial context;
- reveal hierarchy;
- soften major transitions;
- show progress;
- distinguish generated or streamed output from static content.

Avoid motion that is:

- decorative only;
- repetitive;
- large enough to disrupt reading;
- required to understand meaning;
- inconsistent across similar controls.

## Timing

Use a small timing vocabulary:

- instant to 100ms for direct control feedback;
- 120ms to 200ms for hover, press, menu, and tooltip transitions;
- 200ms to 350ms for drawers, popovers, and local layout changes;
- 600ms to 1200ms for rare major shell transitions.

Longer motion should be calm and purposeful. Do not make users wait for routine
state changes.

## Reduced Motion

Respect `prefers-reduced-motion` or equivalent platform settings.

Reduced-motion behavior should:

- disable decorative movement;
- keep state changes understandable;
- avoid parallax;
- avoid repeated shimmer;
- preserve progress and loading feedback through text, shape, or static
  indicators.

## Interaction Feedback

Controls should visibly respond to:

- hover;
- focus;
- press;
- disabled state;
- pending state;
- success;
- error.

Feedback should not resize the control or shift neighboring elements.

## Loading Feedback

Choose the right loading pattern:

- skeletons for layout-preserving data fetches;
- inline pending labels for button actions;
- streamed output for AI generation;
- progress bars for multi-step or long-running work;
- optimistic UI for reversible, low-risk updates.

Avoid making the whole page blank when existing context can remain visible.

## Optimistic Updates

Use optimistic updates when:

- the action is likely to succeed;
- rollback is straightforward;
- the user understands what changed;
- the UI can show pending state until confirmation.

On failure:

- restore previous state;
- explain what failed;
- keep user input where possible;
- offer retry.

## Sound Feedback

Sound can improve UX when it confirms important, user-initiated events. It can
also become intrusive quickly.

Use sound only when:

- the event matters;
- the user initiated or explicitly opted into the feedback;
- the sound is short and restrained;
- visual feedback also exists;
- mute and preference controls are respected.

Good candidates:

- task complete after a long-running operation;
- recording start or stop;
- incoming call or time-sensitive alert;
- successful send in a communication tool when enabled.

Avoid sound for:

- routine hover or click states;
- every AI token or streaming update;
- background automation without user consent;
- errors that already require visual attention;
- anything that cannot be disabled.

## Haptics

When building for platforms with haptics, use them like sound:

- short;
- meaningful;
- user-respecting;
- paired with visual state;
- disabled when platform preferences require it.

## Generated Output Feedback

Generated content should show its lifecycle:

- queued;
- generating;
- tool call in progress;
- partial output;
- ready for review;
- approved;
- failed;
- canceled.

Do not animate ordinary cached content as if it were newly generated.
