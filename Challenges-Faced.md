# Current Engineering Challenges

Marven's hardest problems are not just model quality. They involve building a trustworthy system around replaceable models while keeping the experience useful on local hardware.

## Memory governance

The current SQLite and file-backed experiments need a canonical schema with provenance, consent, validity, correction, supersession, migration, and deletion propagation. Retrieval relevance alone cannot determine whether a memory is true or appropriate to use.

## Evaluation and hallucination control

Marven needs repeatable tests for grounded answers, explicit uncertainty, stale-memory rejection, contradiction handling, privacy leakage, and tool misuse. A compelling conversation or screenshot is not a benchmark.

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
