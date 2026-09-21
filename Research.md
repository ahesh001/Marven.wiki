# Marven Research

Marven is an active research project. This page distinguishes current code experiments from longer-term questions that still require implementation and evaluation.

## Active directions

- **Governed memory:** consent, provenance, validity intervals, trust state, correction, supersession, and deletion propagation.
- **Retrieval:** measure the implemented hybrid lexical/dense/graph baseline with opt-in graded relevance labels before adding late-interaction reranking.
- **Evidence graphs:** bounded, typed links over canonical memory IDs without creating a second source of truth.
- **Graphiti evaluation:** compare an isolated temporal context graph with the same owner-scoped judgments; never allow experimental extraction to write canonical memory.
- **Model orchestration:** replaceable local or optional cloud models behind Heshware-controlled policy and audit layers.
- **Human-state signals:** cautious, contextual cues that adjust communication without diagnosis or fixed personality labels.
- **Local performance:** latency, memory use, model quality, and graceful operation on consumer hardware.
- **Voice and presence:** consent-aware local speech interaction and visual-presence experiments.
- **Safety evaluation:** prompt injection, privacy leakage, contradiction handling, stale-memory rejection, abstention, and over-reliance risks.

## Evaluation standard

A research claim should identify the code or artifact tested, model and version, dataset or prompts, hardware, configuration, baseline, metric, date, and known limitations. Screenshots and single conversations are demonstrations, not evidence of general capability.

For the next memory evaluation phase, collect at least 50 labeled queries with
at least 80% judgment coverage. Report Recall, MRR, NDCG, judged precision,
latency, provenance failures, and deletion/isolation results. The Graphiti
harness exists, but no comparative outcome is claimed before those inputs and
services are available. See [[Retrieval Labels and Graphiti Evaluation]].

## Archived visual-analysis sheets

These images document an earlier visual prototype and where motion or video quality degraded. They are retained as research history and do not describe the current React, Flask, memory, or security architecture.

<img width="1540" height="684" alt="Visual prototype event 40 contact sheet" src="https://github.com/user-attachments/assets/edcd9d48-a65d-4fbc-b982-1ae84a12ef9e" />

<img width="1320" height="1026" alt="Visual prototype event 25 contact sheet" src="https://github.com/user-attachments/assets/23920cfd-dd70-4d42-8b4f-f2e2b255ab2a" />

<img width="1376" height="4500" alt="Selected visual prototype frames" src="https://github.com/user-attachments/assets/076c530e-5a7c-4ba9-a1af-c26564d78d1a" />

## Marven contact sheet

<img width="720" height="1680" alt="Marven visual character contact sheet" src="https://github.com/user-attachments/assets/b263bead-82e9-44e9-b81a-d05994471689" />

See the [README research roadmap](https://github.com/ahesh001/Marven/blob/main/README.md#research-roadmap) and submit substantial proposals through the repository's [Research or Architecture Proposal](https://github.com/ahesh001/Marven/issues/new/choose) form.
