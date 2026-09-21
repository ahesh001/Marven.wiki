# Marven FAQ

## What is Marven?

Marven is Heshware's local-first AI research project for long-term human–AI collaboration. The public repository combines local text and voice prototypes, a React interface, lightweight memory and reflection experiments, permissioned tools, and local model integrations.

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

The prototype includes file-backed chat history, a SQLite memory store, lightweight retrieval, MetaMirror-tagged entries, and reflection archives. These are experiments, not the final governed memory system. The target design adds explicit consent, provenance, validity, trust state, supersession, and deletion propagation.

Do not use the current prototype as the sole store for important or sensitive information. Inspect and back up local runtime data before changing versions.

## Can I delete or disable all memory?

Some local data can be removed manually and some memory behavior is command- or configuration-driven, but the repository does not yet provide a complete, unified deletion interface with verified propagation across every store and index. Full user-controlled deletion is roadmap work and must be tested before a production claim is made.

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
