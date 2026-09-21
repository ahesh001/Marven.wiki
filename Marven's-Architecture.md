# Marven's Architecture

Marven separates the language model from identity, memory, permissions, and truth. The model generates candidate responses; the surrounding Heshware-controlled system should decide what context is eligible, which tools may run, and what information may be stored.

## Target architecture

```mermaid
flowchart TD
    A["Interfaces: CLI, web, voice, future mobile"] --> B["Marven orchestrator"]
    B --> C["Memory admission: extract, propose, consent"]
    C --> D["Canonical memory: records, provenance, validity"]
    D --> E["Search projections: lexical, dense, graph"]
    B --> F["Query planning and retrieval"]
    E --> F
    F --> G["Trust and policy gate"]
    G --> H["Model gateway: Ollama, vLLM, optional cloud"]
    B --> I["Permissioned tools: files, web, devices"]
    I --> B
```

This diagram is the direction of travel, not a claim that every layer is production-complete.

## What exists in the public repository

| Area | Current implementation | Maturity |
| --- | --- | --- |
| Text core | `marven.py`, `marven_cli.py`, and `marven_text_chat.py` | Working prototype |
| Local API | Flask chat, streaming, health, file-analysis, vision, memory, and capability endpoints | Working prototype; interfaces may change |
| Web client | React chat UI with model selection, attachments, policy controls, proposals, and Brain Tour controls | Working prototype |
| Model routing | Ollama through LangChain and an OpenAI-compatible local vLLM adapter | Experimental local inference |
| Memory | Owner-scoped canonical SQLite records, approval-gated proposals, rebuildable embedding/FTS5/evidence-graph projections, hybrid RRF retrieval, graded retrieval labels, and MetaMirror/reflection experiments | Working prototype; extraction and comparative evaluation remain experimental |
| Capabilities | Policy-checked file/network/device access, audit records, and signed self-update proposals | Experimental; not an OS sandbox |
| Voice | Optional local ASR/TTS prototype using Vosk or Faster-Whisper | Separate prototype |
| Mobile/presence | Product concepts, screenshots, and architecture work | Roadmap; no iOS or Android app is shipped here |

## Memory and retrieval

The implemented memory direction is:

1. Preserve a raw episode with its source and visibility.
2. Extract candidate memories without treating them as facts automatically.
3. Apply consent, provenance, sensitivity, duplication, and trust rules.
4. Store approved canonical records and their links to source episodes.
5. Build disposable search indexes and graph projections from canonical IDs.
6. Retrieve candidates, then filter for validity, contradiction, supersession, visibility, and policy.
7. Give the model eligible evidence with enough metadata to cite it or say that the answer is unknown.

The canonical SQLite schema, owner boundary, approval-gated proposals, validity
and supersession fields, rebuildable embedding/FTS5 projections, and bounded
evidence graph are implemented. Retrieval uses candidate union and
reciprocal-rank fusion before graph expansion. Deleting canonical memory
removes its search projections and saved evaluation references.

This is still a research system. The API boundary is not authenticated for a
multi-user deployment, legacy file-backed history and reflection stores have
not been unified behind one deletion interface, and comparative retrieval
results still require reviewed labels. Opt-in graded relevance collection is
now available for that work. See [[Retrieval Labels and Graphiti Evaluation]].

Late-interaction reranking, Graphiti, and any future GNN remain experiments,
not runtime requirements or alternate truth stores.

## MetaMirror and emotional signals

MetaMirror is currently a set of reflection and memory experiments, prompts, tags, and UI concepts. The repository also contains a small lexicon-based emotion heuristic used to adjust response framing. Neither feature can read a person's mind, determine a personality, diagnose emotion, or guarantee a safe or accurate response.

The UI's `Self-aware` option requests additional reflection behavior. It is a feature label, not a claim of consciousness or access to hidden reasoning.

## Security and privacy boundaries

- The Flask API is intended for local development and binds to localhost by default.
- Local-first does not mean data can never leave the machine; configured integrations may transmit it.
- External text, files, webpages, retrieved memories, model output, and tool output are untrusted inputs.
- Capability policy and self-update approvals reduce risk but do not replace operating-system isolation.
- Runtime conversations, memory, logs, model weights, private assets, and credentials must not be committed.
- Retrieval queries, graded labels, exports, and derived experimental graphs are sensitive local data and must not be committed.

See the repository [security policy](https://github.com/ahesh001/Marven/security/policy) and [privacy policy](https://github.com/ahesh001/Marven/blob/main/PRIVACY.md) for current guidance.

## Source of truth

The repository [README](https://github.com/ahesh001/Marven/blob/main/README.md) is the authoritative high-level description. Legacy prompts, experimental directives, Wiki concepts, screenshots, and model-generated text do not override the code, configuration, or published policies.
