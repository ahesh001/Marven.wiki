# Marven FAQ

## What is Marven?

Marven is Heshware's local-first AI research project for long-term human–AI collaboration. The public repository combines local text and voice prototypes, a React interface, governed canonical-memory and retrieval experiments, permissioned tools, reflection research, and local model integrations.

## Is Marven a finished product?

No. The repository is an early-stage research codebase. Interfaces can change, some files are legacy experiments, and the current capability and memory controls are not a production sandbox. There is no stable release channel yet.

## What makes the design different from a standard chat interface?

Marven's target design treats the language model as a replaceable reasoning component. A separate orchestrator should own identity, sessions, memory eligibility, provenance, permissions, audit records, and tool execution. This is an architectural goal; not every target layer is complete today.

## Which models does Marven use?

The default path uses local Ollama models through LangChain. The Flask service also includes an OpenAI-compatible adapter for a separately configured local vLLM server. Model availability and behavior depend on what the user installs and configures.

## Is everything processed locally?

Local execution is the default direction, but it is not an unconditional guarantee. Data can leave the machine if a user configures a remote model endpoint, web connector, cloud speech service, hosted asset, proxy, or other integration. Review [PRIVACY.md](https://github.com/ahesh001/Marven/blob/main/PRIVACY.md) and the active configuration.

## Does Marven collect telemetry or train a global model?

The public repository does not include a hosted Marven telemetry service or a pipeline that trains a global model on conversations. Third-party services and model endpoints have their own data practices, so users must review those separately.

## How does memory work today?

The prototype includes file-backed chat history plus an owner-scoped canonical
SQLite store. Canonical records carry provenance, validity, trust, consent,
visibility, lineage, supersession, and deletion state. Pending proposals stay
out of retrieval until approved. Rebuildable embeddings, SQLite FTS5, reciprocal
rank fusion, and a bounded typed evidence graph retrieve only eligible records.
MetaMirror and some reflection/history stores remain separate experiments.

Do not use the current prototype as the sole store for important or sensitive information. Inspect and back up local runtime data before changing versions.

## Can I delete or disable all memory?

Canonical memory deletion now tombstones the source record and removes its
embedding, lexical, hot-memory, graph, and saved retrieval-label references.
Captured retrieval runs can also be deleted with their labels. The repository
still does not provide one verified interface that deletes every legacy history,
cache, reflection archive, audio file, report, and optional third-party graph,
so a claim of complete account/data deletion would be premature.

## What are retrieval labels and Graphiti?

Retrieval labels are opt-in, correctable grades from `0` (irrelevant) to `3`
(essential) attached to scoped search runs. They let Marven compare retrieval
systems against the same reviewed evidence. Graphiti is an optional temporal
context-graph framework being evaluated in an isolated harness; it is not a
GNN, is not installed in Marven's runtime, and cannot write back to canonical
memory. No performance win is claimed before the required labels are collected.
See [[Retrieval Labels and Graphiti Evaluation]].

## Is memory encrypted?

The repository does not currently provide a general encrypted-memory layer. Use operating-system disk encryption, least-privilege file permissions, and appropriate secrets management. Do not assume that a local JSON, SQLite, history, audit, or cache file is encrypted by Marven.

## What is MetaMirror?

MetaMirror is Heshware's name for a group of reflection, personalization, and memory-governance ideas. The current repository contains prompts, tags, heuristics, archives, and experimental flows; it does not contain a validated psychological model or a completed production subsystem.

## Is the `Self-aware` option a consciousness feature?

No. It asks the backend to add reflection and context-aware processing. Marven does not claim consciousness, sentience, a private inner life, or access to hidden reasoning traces.

## Can Marven detect emotions or personality types?

The prototype includes a small keyword-based emotional signal heuristic. Personality adaptation is primarily a research design documented in this Wiki. These signals can be wrong, should be opt-in when persisted, and must not be treated as diagnoses, fixed identities, or facts about a person.

## Is Marven a therapist, doctor, lawyer, or financial adviser?

No. Marven may support reflection and organization, but it is not a clinical, legal, financial, crisis-response, or emergency service. Model responses can be incomplete or wrong. Use qualified professionals and local emergency resources when appropriate.

## Does Marven guarantee safe or truthful answers?

No AI system can make that guarantee. Marven's design emphasizes user control, permission checks, grounded context, and explicit uncertainty, but outputs still require judgment and verification. Safety policies and evaluation remain active work.

## What are the file, web, and self-update controls?

`marven_local/` contains capability policy, audit logging, public-network URL validation, path-containment checks, plugins, and signed update proposals. These controls reduce risk but do not replace containers, OS permissions, authentication, network segmentation, or code review.

## Is there an iOS or Android app?

Not in this public repository. Mobile and persistent-presence experiences are on Heshware's roadmap. Existing phone screenshots and videos are prototypes or product concepts, not evidence of an App Store or Google Play release.

## How do I run Marven?

Use the repository [README](https://github.com/ahesh001/Marven/blob/main/README.md) for the quick start and [RUN_WINDOWS.md](https://github.com/ahesh001/Marven/blob/main/RUN_WINDOWS.md) for detailed Windows instructions. The current setup expects Python, Node.js for the React client, and a configured model backend such as Ollama.

## How do I contribute or report a problem?

Use the guided [issue forms](https://github.com/ahesh001/Marven/issues/new/choose) for bugs, features, and research proposals. Report vulnerabilities privately through the [security policy](https://github.com/ahesh001/Marven/security/policy). Never publish credentials, private conversations, memory archives, personal data, model weights, or signing material.

## Where is the current roadmap?

The repository [README](https://github.com/ahesh001/Marven/blob/main/README.md#research-roadmap) is the source of truth for current research priorities. Wiki pages provide supporting context and may describe longer-term concepts.
