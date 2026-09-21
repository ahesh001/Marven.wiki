# Personality and Communication Adaptation

Personality-aware communication is a research direction for Marven, not a completed or validated feature in the current public repository. The prototype contains reflection, memory, and emotional-signal experiments, but it does not run the four-layer MBTI scoring system previously described on this page.

## Design intent

If developed, personalization should change **how** information is presented—such as length, structure, pacing, examples, or directness—without changing evidence, safety boundaries, permissions, or the user's access to information.

Useful preferences can often be asked directly:

- concise or detailed;
- step-by-step or big-picture;
- empathy first or solutions first;
- exploratory or decision-focused; and
- direct or gentle wording.

Explicit preferences are easier to inspect and correct than hidden personality inference.

## Guardrails

Any durable personality-related feature should be:

- opt-in and clearly explained;
- based on user-editable preferences and uncertain signals, not fixed labels;
- reversible, deletable, and excluded from model training unless separately authorized;
- separated from medical or psychological diagnosis;
- evaluated for bias across culture, language, disability, and communication style;
- prevented from manipulating trust, dependency, purchasing, politics, or sensitive decisions; and
- unable to weaken security, safety, or factual standards.

## Frameworks

MBTI and Enneagram may be useful as conversational vocabularies, but they should not be treated as scientific diagnoses or stable truth about a person. Trait models such as the Big Five also require careful measurement and context. Marven should prefer a user's stated needs over inferred categories.

## State is not trait

A short message can reflect fatigue, urgency, stress, translation, or the current task rather than personality. Any inference must remain low-confidence, time-bounded, context-specific, and easy for the user to reject.

## Proposed implementation path

1. Start with explicit per-session response preferences.
2. Let users optionally save, inspect, edit, and delete those preferences.
3. Add narrow contextual signals only after consent and evaluation.
4. Record why a communication adjustment was made.
5. Test whether adaptation improves comprehension without increasing dependency or stereotyping.
6. Keep all conclusions and tool permissions independent of the presentation layer.

## Example

The same evidence might be framed in two ways:

**Direct:** “The current plan exceeds the available time. Remove one deliverable or move the deadline.”

**Reflective:** “There seems to be a mismatch between the plan and the time available. Would it help to identify which deliverable matters least or which deadline can move?”

The conclusion stays the same; only delivery changes.

## Historical concept art

The following images are retained as design artifacts, not proof that the described system is implemented or that a user has a particular type.

<img width="800" height="800" alt="Concept diagram for personality-aware communication" src="https://github.com/user-attachments/assets/c8b47256-ca8a-47d1-ba9c-a792852b4048" />

<img width="1080" height="1080" alt="Historical INFJ-oriented concept card" src="https://github.com/user-attachments/assets/9d8886c4-23df-4916-95e4-5246ada9c35a" />

See [[Sample Questions for Personality Types]] for optional communication-preference prompts.
