# Communicate limits and negotiate scope

## Goal

Explain what the restricted pilot can cover and give the sponsor a clear choice about additional scope.

## Steps taken

1. Reviewed the decomposition memo, evaluation gates and production readiness plan.
2. Defined user-facing limitations, mitigations and evidence for expanding capability.
3. Wrote a sponsor response with three scope options and a proposed decision note.

## Commands

```bash
git status --short --branch
git diff --check
```

## Results

- [Limitations statement](../limitations-statement.md)
- [decision] Recommend keeping the restricted pilot scope and using its evidence to prioritise later work.

### Sponsor challenge

> "Can we include every team, shipment updates and ticket-model
> training in the same pilot date?"

### FDE response

I can see the value in all three requests. Including more teams could give more staff timely guidance. Shipment updates could save time on routine changes. Historical tickets might help us understand common enquiries and exceptions. Each changes what we need to prove before delivery.

For every team, we’d need to map permissions, find the owners of each source, check capacity and plan onboarding and support. Shipment updates would require write permissions, validation, user confirmation, an audit trail, a recovery process and a check that the system made the intended change. For ticket-model training, we’d need explicit training rights and a separate evaluation. We’d also have to review data quality, privacy, sensitive content, historical accuracy, outdated guidance and customer-specific exceptions. Permission to train on the tickets is unconfirmed.

**Option 1 – Keep the date and narrow the scope.** Continue with the agreed restricted, read-only policy pilot. Protect the planned budget and delivery target and defer the additions for separate prioritisation. The target date depends on mandatory readiness and release gates.

**Option 2 – Expand the scope and re-estimate after discovery.** Agree which additions matter most, then assess the technical work and risks. Revisit the timeline, budget, dependencies and approvals before committing to expanded delivery.

**Option 3 – Run a separate timeboxed experiment.** Protect the original pilot. Propose a separate two-week lab assessment, subject to approval, for one prioritised addition. Use synthetic tasks to assess value and feasibility. Any shipment write is simulated, and any ticket-related work is limited to assessing eligibility and evaluation needs. Return with evidence, costs and a recommendation. Production expansion requires a separate decision.

I recommend **Option 1**. The current scope, planning budget and delivery target were set around the restricted pilot. Adding teams, writes or training increases delivery, security and evaluation risk before we’ve demonstrated value from policy lookup. I’d use the original pilot evidence to decide where to invest next. The permission and evaluation gates apply across all three options.

**Proposed decision note — pending sponsor review**

### Requested approval

Continue developing and evaluating the restricted, read-only policy assistant within the existing scope, planning budget and delivery target, subject to security, data and feasibility gates. Production deployment requires separate approval.

### Evidence shown

The [demo storyboard](../demo-script.md) uses fictional data and shows expected behaviour. The [evaluation plan](../eval-plan.md#one-week-business-baseline-experiment) proposes comparing verified enquiry resolution times. Its financial example assumes ten minutes and £5 manually, and suggests a potential £2 net saving per enquiry under stated assumptions.

### What it proves

The storyboard makes the intended workflow reviewable. It shows where an approved citation, a non-disclosing refusal, an abstention or an outage message is expected. The existing plans identify the checks needed to validate those expectations.

### What it does not prove

The storyboard supplies no evidence of runtime behaviour, measured savings, capacity, policy accuracy, permission safety or production readiness. The timed rehearsal is pending.

### Unresolved blockers

Verify production identity, permission enforcement, approved sources and versions, data handling and any hosted-transfer approval. Complete independent Security validation, mandatory evaluations and operational ownership and recovery checks before an employee pilot.

### Owners

The FDE coordinates development and evaluation. Halyard policy and data owners approve sources, IT/Security validates identity, permissions and data handling, and the Customer Operations Lead owns operational acceptance. The sponsor owns business approval and the investment decision. A named service owner and technical readiness approvals remain pending.

### Next review date

Propose a review and follow-up demonstration two weeks after the presentation. The date is pending confirmation.

## Observations

Safe abstention is the limitation most likely to surprise employees. They may expect an AI assistant to answer any reasonable question, while Ask Halyard can only rely on approved evidence the employee can access. Clear messages and an established human escalation route explain why the assistant declined and help the employee reach a verified answer.

The recommendation in the [decomposition memo](../decomposition-memo.md) still applies. Assess improved traditional search first. Run the bounded permission-aware experiment only if a material gap remains.
