# Current Engineering Challenges

Marven's hardest problems are not just model quality. They involve building a trustworthy system around replaceable models while keeping the experience useful on local hardware.

## Memory governance

The canonical SQLite schema, owner scope, admission proposals, provenance,
validity, trust, consent, visibility, supersession, migration, and rebuildable
retrieval projections are implemented. The remaining challenge is hardening
those prototype interfaces, unifying legacy stores, authenticating owner scope,
and proving correction/deletion behavior across every optional integration.
Retrieval relevance alone still cannot determine whether a memory is true or
appropriate to use.

## Evaluation and hallucination control

Marven now has deterministic retrieval metrics, a graded-label workflow, and an
isolated Graphiti comparison harness. It still needs a sufficiently large,
reviewed label set and repeatable tests for grounded answers, explicit
uncertainty, stale-memory rejection, contradiction handling, deletion,
privacy leakage, and tool misuse. A compelling conversation or screenshot is
not a benchmark.

## Local performance

Model downloads, inference latency, memory use, ASR/TTS processing, and hardware compatibility vary widely. The project must balance model quality with responsiveness on consumer devices.

## Security and permissions

File, network, device, plugin, and self-update capabilities require least privilege, input validation, auditability, and human approval. The current policy layer is experimental and is not a complete sandbox.

## Privacy and release readiness

Runtime conversations, memory, audio, logs, credentials, model weights, and private assets must stay out of public artifacts. Any future mobile release will also require platform privacy disclosures, permission flows, account/data-deletion behavior, signing, store metadata, and reproducible builds.

## Voice and visual presence

Interruptible speech, microphone consent, noise handling, latency, avatar rendering, and accessible fallback behavior remain active prototype areas. Historical face-to-face media should not be confused with a shipped native app.

## Human-state modeling

Emotion and personality cues are uncertain and context-dependent. They must not become diagnoses, fixed labels, manipulation mechanisms, or hidden profiles. User control and evaluation are prerequisites for durable personalization.

Submit focused research ideas through the repository's [Research or Architecture Proposal](https://github.com/ahesh001/Marven/issues/new/choose) form.
