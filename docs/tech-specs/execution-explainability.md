# Execution Explainability

## Problem Statement

The execution layer (orchestrator, action worker, planner) produces no
explainability data.  When a user submits a goal like "extract knowledge
from this document," they cannot see:

1. **What the plan was** — which steps were chosen, what actions they use,
   how they connect.
2. **Where execution is** — which steps are running, which are done, how
   many inputs a step has processed out of how many.
3. **What happened inside a step** — why did extraction return these
   triples, what ontology subset was selected, what did the LLM see.

The existing RAG and agent services emit rich explainability traces
(Question → Grounding → Exploration → Focus → Synthesis), but these are
disconnected from the execution layer.  There is no way to see the trace
for a specific step within a specific plan run.

### What we want

A caller invoking the orchestrator should be able to see, live and after
the fact:

- The plan that was produced.
- Step-by-step progress (started, 17/30 inputs processed, complete,
  failed).
- Per-step detail from the underlying services.

### Mechanism

Explainability data flows as triples on `explain` output ports — the same
composable port mechanism used for graph data and provenance.  The plan
wires the explain output to the response stream (live visibility), a graph
writer (persistent trace), or both.  No special-case graph writing in the
action worker.

Three contracts:

- **Handler → Orchestrator**: lightweight per-input-processed signals.
- **Orchestrator → Caller**: assembled plan + progress, streamed live.
- **Graph persistence**: the same triples, routed to the triple store for
  async study.

### Constraints

- Action handlers should not need to know the big picture (total counts,
  plan position).
- Existing services that write explainability directly to the graph need
  a transition path (flag to return triples instead).
- The existing `prov:wasDerivedFrom` DAG model works for linking
  plan → steps → action detail.


## Entity Model

TODO: tier 2 — entity types, predicates, provenance linkage.


## Execution Progress

TODO: tier 3 — handler signals, orchestrator aggregation, streaming.


## Action-Level Explainability

TODO: tier 4 — per-action detail, service changes, transition flags.
