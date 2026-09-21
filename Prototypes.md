# Marven Prototypes

This page tracks public prototypes by capability rather than implying a stable product-version sequence. Marven does not yet have a supported `v1`, mobile-store release, or production deployment.

## Repository prototypes

| Prototype | Location | Current status |
| --- | --- | --- |
| Text chat and orchestration | `marven.py`, `marven_cli.py`, `marven_text_chat.py` | Working local prototype |
| Flask API | `server.py` | Working prototype for local development |
| React chat | `marven-react-app/` | Working web prototype |
| Canonical memory and retrieval | `marven_local/memory/`, `marven.py`, and `server.py` | Owner-scoped SQLite schema, approval proposals, hybrid retrieval, and bounded evidence graph; prototype APIs |
| Retrieval labels | `scripts/label_memory_retrieval.py` and retrieval-label API routes | Opt-in graded local evaluation workflow |
| Graphiti comparison | `experiments/graphiti/` | Isolated, pinned research harness; not a runtime dependency and no result claimed yet |
| MetaMirror/reflection | prompts, tags, reflection files, and optional processing | Research prototype |
| Permissioned capabilities | `marven_local/` | Experimental policy and audit layer |
| Self-update proposals | `marven_local/core/selfupdate.py` | Experimental, approval-gated workflow |
| Voice interaction | `marven-voice-interrupt-prototype_cpu_tuned/` | Separate local ASR/TTS prototype |
| LoRA training | `marven-training/` | Optional research tooling |
| Mobile and persistent presence | design and media artifacts | Roadmap; not shipped here |

For setup and maturity details, use the repository [README](https://github.com/ahesh001/Marven/blob/main/README.md).

## Archived face-to-face experiments

The following media documents earlier visual-presence tests. They are historical demonstrations, not current release artifacts or evidence of autonomous real-time behavior.

### Face-to-face test 3

https://github.com/user-attachments/assets/2157836a-42f3-4072-ae9e-919b81336168

### Face-to-face test 4

https://github.com/user-attachments/assets/5aa95fe3-6d34-446f-b0ca-b30f99d6194b

### Face-to-face test 5

https://github.com/user-attachments/assets/74a30467-fce9-4cc5-a990-ac778e29c586

### iPhone 12 visual test

https://github.com/user-attachments/assets/73932814-3416-49f4-acfe-dd362ba9c2ab

The iPhone recording demonstrates a visual prototype only. The public repository does not currently ship a native iOS application.

## Release terminology

Names such as `v0`, `v0.1`, `v1`, `v2`, and `v2.5` appeared in earlier concept notes but were not backed by public Git tags or a documented compatibility policy. Future versions should be created through tagged releases with reproducible artifacts, test results, migration notes, privacy review, and platform-specific release gates.
