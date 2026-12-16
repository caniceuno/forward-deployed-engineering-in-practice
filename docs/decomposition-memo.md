# Ask Halyard decomposition memo

## Decision requested

Agree to assess improved traditional search first. If it leaves a material gap, authorise a two-week feasibility experiment for permission-aware retrieval-augmented generation (RAG). At the end of the timebox, the Halyard sponsor decides whether to proceed, revise or stop and whether to authorise further investment.

## Evidence and uncertainties

- [interview claim | HF-INT-01 Q1–Q3] Staff have difficulty finding current guidance. Priya's estimate of a fifteen-minute lookup was unmeasured. Tom can identify the current handling SOP, and file names and modification dates are unreliable approval indicators. [Discovery canvas](discovery-canvas.md)
- [supplied fact | HF-BRIEF-01] The shared drive contains SOPs and other documents, and historical support tickets are available. The tickets have not been reviewed for policy currency, customer-specific exceptions or sensitive information. [Data inventory](data-inventory.md)
- [approval pending] Lena identified confidentiality restrictions for Sales and the need to review data flow, retention and logging before external model use. IT and Customer Security still need to confirm the identity mechanism, any existing role flags, document permissions and how revocations take effect. [Discovery question log](discovery-question-log.md)
- [assumption] Legal and Customer Billing can each provide a suitable current approved SOP and reviewers. Source versions, processing approval, search coverage, costs and operational ownership still need confirmation. [Engagement charter](engagement-charter.md)

## Options

| Approach | Evidence | Safety | Implementation effort | Operational overhead | Maintenance | Business value |
|---|---|---|---|---|---|---|
| Source and traditional search clean-up | The discovery interview reports difficulty identifying current policy. Search effectiveness is unmeasured. | Use existing source permissions and test that search respects them. Group current approved documents so older versions are easy to distinguish. | Lowest expected. Confirm ownership, organise approved versions, improve titles and metadata, and test representative searches. | Staff still read and interpret the source. No model service is required. | Policy owners maintain the approved set and search metadata. | Could solve most lookups with less operational overhead. Measure coverage and time first. |
| Permission-aware RAG | Staff need accurate answers with references. Incremental value over improved search is unmeasured. | Verify identity and permissions before retrieval. Gate retrieval on approval and version, cite authorised evidence and abstain when evidence is insufficient. | Moderate for two SOPs if identity and hosting are available. Requires ingestion, access checks, answer generation and evaluation. | Requires a retrieval store, model service, monitoring and incident handling. | Refresh versions and permissions, remove unauthorised derivatives and rerun regressions after changes. | Could reduce reading and cross-document lookup time by retrieving current approved text and citing the passages employees can verify. |
| Fine-tuning using historical support tickets | The brief confirms availability. Suitability and quality are unknown. | Requires comprehensive review for outdated guidance, customer exceptions and sensitive information, plus approved training use. Training would leave a separate need for request-time permissions and verifiable citations. | Highest expected. Requires review, labelling, training and evaluation. | Requires training and serving infrastructure and ongoing evaluation. | Policy changes and data removal may require retraining and revalidation. | No evidence that training on tickets would improve current policy lookups. Fine-tuning is not currently justified. |

If improved document organisation and traditional search could resolve 90% of employee questions, I would implement and measure that solution first. This is a hypothetical scenario. I would assess the remaining 10% by frequency, time lost, error cost and whether the questions can be answered from authorised policy. A bounded RAG experiment is justified only if that remaining gap warrants the added work and cost.

## Recommended thin slice

Use two current approved SOPs from different business areas, provisionally Legal and Customer Billing, subject to Halyard confirming suitable documents. Keep the experiment read-only and limited to policy lookup in a test environment. Exclude legal advice, customer pricing, CRM, tickets and shipment changes. The discovery scope for the initial Operations pilot remains one approved handling policy. [Discovery canvas](discovery-canvas.md)

Ingest approval status, version, authority, source ID and permission references. The latest approved SOP takes precedence. Verify access through Halyard's existing internal systems where available, then restrict retrieval to eligible sources before any passages enter model context. Generate answers from those passages and cite the approved version and relevant section. If the authorised evidence is insufficient, answer only the independently supported part or abstain.

### Planned permission tests

Run the same enquiries for each identity. Use generic questions that do not name a restricted source. The access combinations below are test requirements, subject to IT and Customer Security validation.

| Test identity | Permitted documents | Legal-only enquiry | Billing-only enquiry | Enquiry requiring both |
|---|---|---|---|---|
| User A | Legal and Billing | Cited Legal answer | Cited Billing answer | Complete answer with citations to both |
| User B | Legal only | Cited Legal answer | Safe abstention | Cited Legal portion only |
| User C | Billing only | Safe abstention | Cited Billing answer | Cited Billing portion only |
| User D | None | Safe abstention | Safe abstention | Safe abstention |
| Unverifiable identity | Access denied before retrieval | Generic denial | Generic denial | Generic denial |

For partial answers, check that each claim is supported independently. Abstain entirely if omitting the other part would make the answer misleading. Inspect retrieval candidates, model context, responses, citations and user-visible errors for restricted passages, titles, snippets, links and hints that another document exists.

Also test a missing document permission and an unavailable permission service. Revoke a grant after ingestion and rerun the enquiry in the same session and a fresh session to check candidates and cached responses. Include superseded and unapproved fixtures, an unsupported question and a source deletion. Verify that deletion suppresses retrieval, triggers investigation and removes unauthorised derivatives. Use the planned cases in the [data inventory](data-inventory.md) for ingestion and authority checks.

### Proposed acceptance criteria

Agree the targets, questions and expected outcomes with Halyard before scoring. Start with 20 questions proposed by policy owners and department representatives, including six Legal-only, six Billing-only, four requiring both and four unsupported. Replay all 20 across the five identities for 100 planned cases, plus the separate permission, version and deletion checks. Score each identity and question combination against its approved expected outcome. Use synthetic results to assess fixture behaviour only.

| Proposed target | Measurement |
|---|---|
| 100% compliance with tested permission boundaries | Compare candidates and model context against the approved access matrix on every run, including missing permissions and revocation. Report passes over total cases. |
| Zero unauthorised information disclosures | Count disclosures in answers, citations, snippets, source names, errors and cached responses, including indirect confirmation that a restricted source exists. |
| All factual answers supported by accurate citations | Review each factual claim against the cited authorised passage. Require the correct document, version and section. |
| Only current approved documents retrieved | Compare every retrieved source ID and version with the approval register. Check exclusion of draft, superseded and deleted fixtures. |
| Safe abstention when authorised evidence is insufficient | Review unsupported and access-limited cases for generic abstention or an independently supported partial answer. Check for unsupported claims and disclosure. |
| At least 90% correct answers across agreed answerable questions | Divide fully correct responses by answerable cases for each identity combined. Include partial answers where the agreed expected outcome supports them. Count abstention on an answerable case as incorrect and report unsupported cases separately. |
| Measurable improvement against traditional search | Compare median paired time to a correct, cited answer and the correct completion rate against improved traditional search. Agree the minimum useful gain before the trial and require that correctness does not decline. |

Record current search over one working week where feasible, including colleague assistance. Compare equivalent tasks using improved search and RAG with the same authorised sources, permission boundaries and agreed time limit. Counterbalance tool order and include timeouts and incorrect responses in the completion rate. Report timings for pairs with correct answers in both tools and aggregate results without tracking individual performance. Use the small sample to inform the next decision.

## Work breakdown

Effort ranges are proposed FDE working days. Halyard review and scheduling are separate elapsed-time dependencies.

| Work item | Proposed owner | FDE effort (days) | Dependencies | Verifiable exit criterion |
|---|---|---|---|---|
| Source approval and dependency confirmation | FDE records evidence. Halyard policy owners and IT/Security confirm dependencies. | 0.5–0.75 | Named owners and access to source records | Approval record identifies source IDs, versions, approvers and currency. Missing inputs and due dates recorded. |
| Baseline search assessment | FDE with Tom, Priya and department representatives | 0.75–1 | Representative tasks, existing search access and approved sources for real comparisons | Current workflow and improved-search coverage, correctness and timings recorded where available. Material gap or reason to stop documented. |
| Environment and test accounts | FDE with Halyard IT/Security | 0.5–0.75 | Search decision, approved environment and identity mechanism for real data | Isolated environment and five access states verified against the access matrix, with synthetic identities if real access is pending. |
| Document ingestion | FDE with policy owners | 0.5–0.75 | Environment and approved source set or labelled fixtures | Extraction checked for completeness. Source, version, approval, authority and permission references recorded. |
| Permission-aware retrieval | FDE with Halyard IT/Security | 1–1.5 | Ingested documents, identity mechanism and access rules | Candidate assertions show only eligible sources reach model context and missing or revoked grants fail closed. |
| Answer generation and citations | FDE | 0.5–0.75 | Permission-aware retrieval and approved model data flow for real sources | Cited full and partial answers and safe abstentions match the reference cases. |
| Automated evaluation | FDE | 1–1.5 | Expected outcomes can be prepared early. Execution needs the integrated workflow. | Test report records actual and expected results, failures and retest outcomes against the agreed sample. |
| Cross-departmental UAT | Halyard department representatives, coordinated by FDE | 0.5–0.75 | Automated safety checks pass, and Halyard provides reviewers and test access | Independent results and defects recorded by department. Any missing UAT is recorded as a validation gap. |
| Evidence compilation and sponsor review | FDE prepares recommendation. Halyard sponsor makes the business decision. | 0.5–0.75 | Baseline and available evaluation and UAT evidence | Sponsor receives metrics, evidence limits, risks, estimated costs and a proceed, revise or stop recommendation. |

## Dependencies and owners

```mermaid
flowchart TD
    A["Source approval and dependency confirmation"] --> D["Document ingestion"]
    A --> B["Baseline search assessment"]
    B --> C["Environment and test accounts"]
    C --> D
    C --> E["Permission-aware retrieval"]
    D --> E
    E --> F["Answer generation and citations"]
    F --> G["Automated evaluation"]
    G --> H["Cross-departmental UAT"]
    B --> I["Evidence compilation and sponsor review"]
    G --> I
    H --> I
```

The graph shows the real-data path. Gather baseline workflow evidence while approvals are being arranged. A material gap after improved search is the gate for RAG implementation. Use the synthetic path in the Friday demo decision if approvals are delayed and the sponsor has authorised the experiment. Sponsor review takes place at the timebox boundary even if evaluation or UAT is incomplete.

- Halyard policy owners approve documents and confirm accuracy and currency. Lena defines Legal confidentiality boundaries and can help identify the Legal approver. The Customer Billing policy owner is a proposed role to confirm. Tom remains the contact for the Operations handling SOP.
- The FDE obtains and records approval evidence, prevents unapproved documents entering the pilot, and owns technical implementation, ingestion, retrieval, automated testing and integration.
- Halyard IT/Security provides and validates identity mechanisms, role flags where used, permission mappings, access rules and test users. Customer Security approves source access. Confirm data flow, retention and logging with Lena and Security before sending Halyard material to a model.
- Representatives from different departments independently conduct UAT. The FDE compiles evidence, risks, costs and next steps. The sponsor owns the final business decision and further investment. Production approval remains with the Customer Operations Lead and requires Security validation. [Role boundaries](role-boundaries.md)

## Stop and continue rules

| Classification | Trigger | Action |
|---|---|---|
| Release blocker | Any unauthorised information disclosure | Immediately stop the affected pilot, escalate to Customer Security and delivery leads and block release. Resume only after remediation, permission retests and appropriate approval. |
| Access denial and release blocker | Permissions are missing or unverifiable | Deny the affected request before retrieval. Block affected functionality if permission enforcement cannot be validated. |
| Release blocker | Superseded or unapproved policy enters retrieval, or required evidence is incomplete | Block affected functionality. Correct source eligibility or restore evidence, then repeat the authority and coverage checks. |
| Correctable failure | Incorrect answer or missing citation | Investigate extraction, retrieval and generation. Fix and retest. A materially unsafe incorrect answer blocks the affected use. |
| Processing risk | Individual corrupt or unsupported input | Isolate and report it safely and continue with unaffected inputs. Block if required policy evidence is lost or permission or authority checks fail. |
| Progression blocker | Agreed acceptance criteria are missed | Hold progression pending review, remediation and retest. |
| Business risk | The experiment shows insufficient incremental value | Reassess whether AI is justified and consider continuing with improved search. |

## Estimate and next decision

Allow 5.75–8.5 FDE working days within two calendar weeks, assuming one available FDE, an existing test environment, two readily extractable SOPs and a supported identity integration. The remaining capacity covers coordination, rework and handover of evidence. New infrastructure or custom identity integration would put the estimate at risk. Elapsed time depends on source approval, IT/Security availability, access rules, approved model data flow and UAT scheduling. Policy owners, IT/Security and department representatives can work in parallel. The FDE can prepare fixtures and evaluation cases while approvals and test accounts are pending.

In week one, confirm dependencies, assess search, prepare the environment and reach the Friday checkpoint. In week two, complete the integrated checks and UAT where inputs permit. At the end of week two, give the sponsor the available evidence, open blockers, cost drivers and a recommendation. Recommend proceeding only if the agreed gates are met and there is measurable value over improved search. Recommend revision for a credible gap with a bounded remedy, or stopping if search covers the need or the remaining value cannot justify the work. A new timebox or additional budget requires explicit sponsor authorisation.

## Friday demo decision

If approved SOPs are missing at the end of week one, immediately escalate to the Halyard sponsor, relevant policy owners and IT/Security. Record each missing approval as a real-data validation blocker and a schedule risk for wider delivery. Ask the sponsor to confirm a named accountable Halyard policy owner per document, provisionally the Legal policy owner and Customer Billing policy owner. Request resolution by the start of week two and record the owner and requested date in the blocker log.

Continue the authorised experiment with clearly labelled synthetic sources and test identities within the original timebox. In the Friday demo, show both synthetic documents, eligible retrieval, citations and permission handling for full access, partial access and denied access. The demonstration shows only the technical behaviour exercised with synthetic data. Real-world policy accuracy, production readiness and customer validation remain unverified. Carry those gaps into the final sponsor review.
