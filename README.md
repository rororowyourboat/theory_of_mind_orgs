# Theory of Mind Orgs

A concept demo for the future of information retrieval and knowledge management.

## Thesis

Information does not arrive in one shape.
Different data types need different:

- schemas
- storage environments
- ingestion pipelines
- indexing strategies
- retrieval strategies

A useful memory system should treat **episodic**, **semantic**, and **procedural** memory as distinct projections over the same underlying event history.

## Core Idea

Instead of forcing everything into one flat search index, build a system that supports:

- **Episodic memory** — raw events, conversations, observations, decisions
- **Semantic memory** — distilled facts, beliefs, summaries, stable abstractions
- **Procedural memory** — repeated workflows, habits, playbooks, routines

These are not separate truths. They are derived views.

## Architecture View

This demo is based on an **event-sourcing model of memory**:

- the **event log** is primary
- all memory types are **projections**
- projections can be recomputed when the logic improves
- provenance stays attached to every derived belief

### Write time

At write time, the system should:

1. capture the raw event
2. classify the memory shape
3. enrich metadata and provenance
4. persist into the event log
5. update the relevant projections and indexes

### Query time

At query time, the system should:

1. infer user intent
2. route the query to the right memory type
3. retrieve from the relevant projections
4. fuse results across sources
5. return answers with provenance

## Indexing Strategy

A single index is not enough.

The system should maintain multiple indexes, each optimized for a different retrieval mode:

- **Lexical index** — exact phrasing and textual recall
- **Vector index** — semantic similarity and fuzzy matching
- **Temporal index** — recency, ordering, and time-based recall
- **Graph index** — entities, relationships, and dependencies
- **Policy / tenant index** — access control, boundaries, and governance

## Search Strategy

Search should be intent-aware, not just top-k retrieval.

A query router should:

1. detect intent
2. select memory type(s)
3. query the relevant projections
4. rerank and fuse results
5. return a grounded answer with citations

Example mappings:

- **“What happened?”** → episodic retrieval
- **“What do we believe?”** → semantic retrieval
- **“What should I do?”** → procedural retrieval
- **“Why did we decide this?”** → provenance + event reconstruction

## Demo Narrative

The demo should show that modern knowledge management can be:

- structured without becoming rigid
- flexible without becoming chaotic
- searchable without losing provenance
- abstractable without losing history

### Example scenarios

- reconstructing a decision trail for a client
- rolling back a bad consolidation
- answering the same question from episodic vs semantic memory
- generating a workflow from repeated behavior

## Design Question

The key architectural question is:

**What is the system allowed to forget, and what must it always be able to reconstruct?**

That answer determines the memory model.

## Why This Matters

Most current systems collapse everything into text chunks and similarity search.
That works until you need:

- explanation
- rollback
- auditability
- multi-client isolation
- durable provenance
- changing abstractions

This project explores a better default.
