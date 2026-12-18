# Record the architecture decision

## Goal

Recommend a permission-aware search architecture for the Ask Halyard lab and decide how to respond to a simulated citation cache leak.

## Steps taken

1. Reviewed the recorded deployment, source and access constraints, including HF-INT-01 Q5.
2. Compared PostgreSQL with pgvector, managed search and non-generative source search.
3. Documented the lab recommendation, verification plan and conditions for revisiting it.
4. Recorded containment, rollback, cache invalidation and retest decisions for the tabletop.

## Commands

```bash
git diff --check
```

## Results

- [ADR 0001: Permission-aware policy pilot](../adr/0001-permission-aware-policy-pilot.md)
- [Tabletop: citation cache leak](../production-readiness-plan.md#tabletop-citation-cache-leak)
- [decision] Recommend local PostgreSQL with pgvector for the lab and disable generated-answer and citation caching in the initial pilot. The tabletop decision is no-go.
- [approval pending] Implementation, production evidence and stakeholder approval are Not verified.

## Observations

> What evidence demonstrates that our permission enforcement remains effective across all retrieval paths, including vector search, cached citations and newly introduced features, and how do we continuously verify that no unauthorised information is exposed?

A future engineer needs versioned access decisions, retrieval traces and regression results to see which boundaries were tested and to detect when a new path bypasses them.
