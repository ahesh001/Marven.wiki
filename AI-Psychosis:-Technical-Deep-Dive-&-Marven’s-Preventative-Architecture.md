# Technical Failure Modes and Preventative Architecture

This page uses `AI psychosis` only as a legacy label for a set of software failure modes. More precise terms are hallucination, context poisoning, prompt injection, persona inconsistency, memory contamination, unsafe emotional mirroring, and unbounded feedback.

## Threat model

| Failure mode | Example impact | Current mitigation | Remaining work |
| --- | --- | --- | --- |
| Hallucinated identity or capability | Model claims consciousness, authority, or tools it does not have | Grounding prompts and explicit responsible-claims policy | Automated behavioral evaluation and UI provenance |
| Memory contamination | Untrusted content becomes durable “fact” | Owner-scoped canonical records, approval-gated proposals, provenance, consent, and trust state | Harden extraction and admission review; unify legacy stores |
| Stale or contradictory memory | Superseded information is retrieved as current | Validity intervals, supersession chains, eligibility gates, and rebuildable projections | Contradiction proposals and broader deletion/update evaluation |
| Prompt injection | External content alters instructions or tool behavior | Permission checks, path validation, network validation, and bounded capabilities | Stronger content isolation, capability tests, and adversarial evaluation |
| Self-reinforcing reflection | Generated text is repeatedly treated as evidence | Optional reflection path and separate artifacts | Strict lineage, bounded iterations, and prohibition on model output becoming truth without review |
| Emotional escalation | Model mirrors paranoia, panic, hostility, or dependency | Basic emotion heuristic and response prompts | Curated tests, human review, crisis boundaries, and over-reliance evaluation |
| Tool or update misuse | Model writes files, reaches private services, or applies unsafe changes | Capability policy, audit logs, public-IP checks, and signed approval proposals | OS isolation, authentication, narrower scopes, and release hardening |

## Architectural rule

The model is not the source of truth. It should not own identity, permissions, or canonical memory. The surrounding orchestrator should:

1. label the source and scope of every input;
2. admit durable memory only through explicit governance;
3. retrieve candidates without treating relevance as truth;
4. filter for provenance, validity, contradiction, visibility, and policy;
5. grant tools through least-privilege capabilities;
6. record consequential actions in an audit trail; and
7. preserve human approval and rollback for system changes.

## Current implementation versus target design

The public code contains useful building blocks, but it does not yet implement an immutable identity core, fully isolated user/AI/context channels, a validated personality engine, encrypted canonical memory, or complete jailbreak resistance. Earlier descriptions that used words such as `eliminates`, `immutable`, or `prevents` were design aspirations rather than verified guarantees.

## Evaluation requirements

Claims about stability should be tested across models, context lengths, sampling settings, adversarial prompts, poisoned retrieval records, conflicting memories, and multi-turn conversations. Results should report failures and confidence intervals, not only successful examples.

Marven does not claim sentience, literal self-awareness, automatic truth detection, or clinical insight. See [[Marven's Architecture]] for the current system map.
