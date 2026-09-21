# Retrieval Labels and Graphiti Evaluation

Marven's deterministic retrieval baseline is now the reference system for
future memory experiments. It combines owner-scoped eligibility gates,
embedding and SQLite FTS5 candidates, reciprocal-rank fusion, and bounded typed
graph expansion over canonical memory IDs.

## Label collection

Marven can capture an explicitly requested retrieval run and attach correctable
graded relevance judgments:

| Grade | Meaning |
| --- | --- |
| `0` | Irrelevant |
| `1` | Marginal |
| `2` | Relevant |
| `3` | Essential |

Reviewers can also identify relevant canonical memories the returned top-k
missed. Retrieval capture is off by default. Plaintext mode retains the query
for reproducible evaluation; hash-only mode retains a query hash for audit but
is excluded from the reusable export by default. Saved result snapshots contain
IDs and ranking metadata, not duplicated memory text.

Queries, IDs, labels, and exports may still be sensitive. They should remain
local, access-controlled, and outside Git. Deleting canonical memory scrubs its
saved result and label references; captured runs can also be deleted with their
labels.

## Why evaluate Graphiti?

[Graphiti](https://github.com/getzep/graphiti) builds a temporal context graph
from episodes using an LLM, embeddings, and a separate graph database. Marven
can learn from its episode provenance, temporal facts, invalidation, entity
relationships, and hybrid search. Graphiti is **not** a graph neural network,
and using it does not train a GNN.

The current decision is to benchmark Graphiti only as an isolated, derived
retrieval system:

```mermaid
flowchart TD
    A["Governed canonical memory"] --> B["Approved owner-scoped export"]
    B --> C["Isolated Graphiti group"]
    C --> D["Results mapped to canonical IDs"]
    D --> E["Offline metrics and safety report"]
    E -. "no write-back" .-> A
```

The experiment pins `graphiti-core==0.30.2`, defaults to loopback model and
Neo4j services, creates a fresh group for each distinct captured agent/session
and policy-filter scope, disables Graphiti telemetry and raw episode storage,
and has no canonical write-back path. A separate graph can still contain
sensitive derived facts and entities, so it must be protected and destroyed
when its approved evaluation retention ends.

## Decision gates

The first report should recommend continued evaluation only after all of these
initial conditions hold:

- at least 50 labeled queries;
- at least 80% average judgment coverage;
- NDCG gain of at least 0.05 at the largest evaluated cutoff;
- recall regression no worse than 0.02; and
- zero episode references that cannot be mapped to the correct owner-scoped
  canonical memory.

Even a passing report is not approval for runtime integration. Correction and
deletion propagation, tenant isolation, adversarial extraction, temporal
updates, abstention, failure recovery, latency, resource use, and provider cost
must also be tested.

## Current result

The evaluation harness and label schema are implemented for review. A Graphiti
quality result has **not** been claimed yet because the minimum reviewed label
set and local evaluation services are prerequisites. Until those measurements
exist, Marven keeps the deterministic baseline.

See [[Marven's Architecture]], [[Research]], and the repository's
[research roadmap](https://github.com/ahesh001/Marven/blob/main/README.md#research-roadmap).
