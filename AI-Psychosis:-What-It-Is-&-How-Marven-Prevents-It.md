# “AI Psychosis”: Terminology and Marven's Approach

`AI psychosis` is an informal and potentially misleading phrase. It is not a clinical diagnosis for software, and it should not be used to equate model failures with a human mental-health condition. In this Wiki, the phrase refers only to technical behaviors such as hallucinated self-descriptions, contradictory persona claims, ungrounded memory, escalating feedback loops, or outputs that reinforce a user's false premise.

## Relevant technical failure modes

- unsupported claims about identity, consciousness, goals, or capabilities;
- confusion between user statements, model output, retrieved content, and system policy;
- stale, contradictory, or fabricated memories presented as facts;
- repeated self-referential generation that amplifies earlier errors;
- emotional mirroring that escalates paranoia, panic, hostility, or dependency; and
- prompt injection that changes tool use or crosses a permission boundary.

## How Marven is intended to reduce risk

Marven's target architecture keeps identity, governed memory, permissions, audit records, and tool execution outside the replaceable model. It also aims to preserve source provenance, filter retrieved context through trust and policy checks, require approval for sensitive actions, and prefer explicit uncertainty over invented certainty.

The current repository implements important parts of that direction: an
owner-scoped canonical memory schema, approval-gated memory proposals,
eligibility filters, deterministic hybrid retrieval and an evidence graph,
reflection prompts, a basic emotion heuristic, policy-checked capabilities,
audit records, path and network validation, and approval-based update
proposals. Authentication, unified deletion across legacy stores, and broad
behavioral evaluation remain incomplete.

## What Marven cannot guarantee

The prototype cannot guarantee a stable persona, truthful memory, jailbreak resistance, emotional safety, or protection against every feedback loop. Persistent memory can preserve errors as well as useful context. Prompts can be bypassed. Model behavior changes with model version, quantization, context, sampling, and configuration.

Mitigation requires evaluation, provenance, bounded tool permissions, user review, correction and deletion workflows, and a willingness to say that a claim is unknown.

## Human mental-health boundary

Marven is not a therapist or crisis service and should not validate delusions, diagnose a person, or claim special insight into their mental state. If a conversation involves immediate risk or serious distress, seek qualified human support or local emergency resources.
