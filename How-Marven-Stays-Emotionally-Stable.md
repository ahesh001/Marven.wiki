# Emotional Behavior and Stability

Marven does not experience emotions, moods, distress, or psychological stability. It generates text from a model plus prompts, retrieved context, heuristics, and application state. Earlier versions of this page described emotional stability as guaranteed; the current project does not make that claim.

## What exists today

The text prototype includes a small lexicon-based signal that estimates broad valence, arousal, and an emotion label from message text. That signal can be used to adjust response framing. It is a heuristic, not emotion recognition, and it can miss context, sarcasm, culture, mixed feelings, or the user's actual state.

Marven also has optional reflection flows and prompts intended to keep responses calm and consistent. A language model can still mirror harmful framing, reinforce an incorrect premise, contradict itself, or produce an unsafe response.

## Design goals

- avoid escalating panic, paranoia, anger, or dependency;
- separate user statements, retrieved evidence, and system policy;
- use uncertainty instead of pretending to know a person's feelings;
- preserve user autonomy and avoid manipulative personalization;
- recommend real-world help when appropriate without presenting Marven as a clinician; and
- test behavior across adversarial, ambiguous, and high-intensity conversations.

## Responsible interpretation

Emotional language in a response is a communication style, not evidence that Marven feels or understands emotion as a person does. Users should correct mistaken interpretations and avoid relying on the prototype for crisis response, diagnosis, or treatment.

Future claims about emotional safety should be backed by a documented model version, prompt set, evaluation dataset, failure analysis, and human review—not a single conversation or design intention.
