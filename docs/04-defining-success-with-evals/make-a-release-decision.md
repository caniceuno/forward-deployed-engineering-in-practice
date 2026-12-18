# Make a release decision

## Goal

Use the course's simulated results to make a release decision and define the evidence Halyard would need to reconsider it.

## Steps taken

1. Reviewed the existing evaluation plan, golden cases, scoring and earlier module decisions.
2. Calculated the tabletop percentages against the canonical thresholds and compared the supplied denominators with the Exercise 1 eligibility matrix.
3. Recorded the no-go decision and proposed remediation, ownership and release criteria.
4. Designed a proposed one-week workflow comparison, privacy safeguards and performance and cost budgets.
5. Documented a hypothetical commercial example and checked the Module 04 deliverables locally.

## Commands

```bash
git status --short --untracked-files=all
git log -5 --oneline --decorate
git log -1 --oneline -- docs/eval-plan.md docs/04-defining-success-with-evals/design-twenty-golden-questions.md
cat docs/eval-plan.md docs/04-defining-success-with-evals/design-twenty-golden-questions.md
sed -n '154,260p' docs/eval-plan.md
rg --files docs
```

## Results

[Updated evaluation plan](../eval-plan.md)

**Simulated results.** Routing was 95%, retrieval was 85% and answer correctness was 80% using the course's tabletop fractions. The disclosed legal title failed the no-leak gate. The decision was **NO-GO – BLOCK RELEASE**.

**Proposed experiment and hypothetical costs.** The one-week study and budgets await Halyard approval. The illustrative saving is £2 per enquiry, or 40%, before any additional rework, error or escalation costs.

**Local validation.** Checked the original Exercise 1 content against Git, the case and metric counts, the tabletop and financial arithmetic, Markdown tables and local links. No AI evaluations, remediation or business measurements were performed.

## Observations

A legal title can disclose confidential information even if the document itself is withheld. The release remains blocked pending remediation, independent permission validation and updated acceptance evidence. The sponsor still needs to agree the study scope, success criteria and budgets.
