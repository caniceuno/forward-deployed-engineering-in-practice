# 0001: Permission-aware policy pilot

Status: Proposed; approval pending

## Context

Ask Halyard must retrieve approved operational guidance without disclosing restricted legal information, including titles and snippets. HF-INT-01 Q4 records Lena's Sales access restriction. HF-INT-01 Q5 records that sending documents to an externally hosted model has not been approved and that data flow, retention and logging need review. The standalone interview and any subsequent hosted-transfer approval are Not verified. [Discovery canvas](../discovery-canvas.md)

Production identity and trusted permission mappings require Halyard IT/Security approval. Policy owners must approve sources and current versions, and the platform team's operating ownership remains pending under HF-INT-01 Q10. The initial Operations pilot remains read-only and limited to approved handling policy. The lab evaluates feasibility within these constraints. The case for AI still depends on a material gap after improved traditional search. [Discovery question log](../discovery-question-log.md) · [Decomposition memo](../decomposition-memo.md)

## Options

### 1. PostgreSQL with pgvector

A local database can keep source versions, access records and vector retrieval together for review. It supports semantic matching of differently worded policy questions and allows the lab to avoid externally hosted inference while the HF-INT-01 Q5 review is pending. The team would own index tuning, recovery and database maintenance. That work matters because operating ownership is unconfirmed under Q10, and local inference throughput and cost against the Module 04 budgets are Not verified. [Discovery canvas](../discovery-canvas.md) · [Proposed budgets](../eval-plan.md#proposed-performance-and-cost-budgets)

### 2. Managed search

Managed indexing and scaling could reduce database maintenance while Halyard's operating ownership is unresolved under Q10. Relevance, filter support and recurring cost would still need measurement. If hosting moves source material, embeddings or telemetry outside the approved boundary, the data flow, retention and logging need review before use. Q5 covers externally hosted models and does not establish approval for a managed search deployment. Provider filters would also need to preserve Halyard's Q4 restriction on legal metadata. [Discovery canvas](../discovery-canvas.md)

### 3. Non-generative source search

Organising approved SOPs and improving traditional search can reuse the existing workflow and, where verified, source permissions. It avoids generation overhead and externally hosted model transfer under Q5. Approval metadata and search permissions still need verification under Q3 and Q4. Employees still read and reconcile results, so lookup effort may remain for paraphrased questions or cross-document enquiries. Incremental value must be measured against this option before further AI investment. [Discovery canvas](../discovery-canvas.md) · [Decomposition memo](../decomposition-memo.md)

## Decision

Recommend local PostgreSQL with pgvector and local inference for the lab, using one shared permission-aware search index. Route every retrieval through a mandatory server-side authorisation chokepoint. Resolve current grants from a trusted identity and access system, filter on those grants and approved source versions before returning candidate data, and deny access when identity or permissions are unverifiable. Semantic similarity cannot grant access. Restricted content, filenames, citations and metadata must stay outside model context and user-visible output.

Disable generated-answer and citation caching in the initial pilot. Revalidate access on every request without relying on cached permission decisions. Production promotion requires verified identity, source-owner approval, accepted operating ownership and all mandatory evaluation and readiness gates. [Production readiness plan](../production-readiness-plan.md) · [Module 04 evaluation gates](../eval-plan.md#official-evaluation-metrics)

## Consequences

- Centralised permission enforcement simplifies review. A defective filter could expose information across departments through the shared index.
- Local inference may constrain throughput. Disabling answer and citation caching may increase latency and compute costs. Production availability and performance are Not verified.
- Future answer or citation caching requires a separate permission-aware design, access revalidation, invalidation controls, Security review and regression tests before enabling it.

## Verification

[approval pending] The following checks are planned. Implementation, execution and approvals are Not verified.

- Run negative ACL checks and positive controls, cross-user isolation, missing permissions and revocation across existing and new sessions. Check restricted filenames, metadata, citations, model context and content on every retrieval path.
- Evaluate current approved sources and test direct and indirect prompt injection. Verify that retrieved text cannot alter authorisation or invoke unapproved actions.
- Rehearse rollback of the application, model, prompt and configuration, recover or rebuild the index and verify cache invalidation, current source versions and grants after recovery.
- Run the [Module 04 release gates](../eval-plan.md#official-evaluation-metrics) with their existing thresholds, coverage and denominators. Run G21 as a separate revocation regression. Any unauthorised disclosure blocks release. Obtain independent Security validation before progression.

## Revisit triggers

| Trigger | Action |
|---|---|
| Any confirmed unauthorised disclosure | Block release, contain the affected path and require Security-led investigation and regression evidence before reconsideration. |
| End-to-end measurements miss the proposed Module 04 P50 10-second or P95 30-second response limit | Profile inference and retrieval, then compare changes or alternatives against the same workload and access controls. [Proposed budgets](../eval-plan.md#proposed-performance-and-cost-budgets) |
| Measured AI operating cost exceeds the proposed maximum £2 per enquiry | Review inference, retrieval and allocated operating costs. Reassess the design and bring the trade-off to the sponsor. [Proposed budgets](../eval-plan.md#proposed-performance-and-cost-budgets) |
| Load or replay tests show indexing backlog, missed agreed freshness, or capacity exhaustion | Isolate the bottleneck and benchmark tuning or another search option before expanding scope. |
| Halyard records a change to deployment or hosted-transfer conditions | Review the approved data flow, retention and logging scope with Lena and Security before reassessing hosted options. |
| A change proposes answer or citation caching | Require a separate design and approval covering access revalidation, cross-user isolation, invalidation and revocation regression before enabling it. |
| Halyard changes identity providers, grant semantics or permission requirements | Revalidate the authority mapping and all retrieval paths and repeat denial and revocation tests before promotion. |
