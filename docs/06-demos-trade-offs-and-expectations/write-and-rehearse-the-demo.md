# Write and rehearse the demo

## Goal

Prepare a ten-minute sponsor presentation for the restricted Ask Halyard pilot and record the evidence still needed from rehearsal.

## Steps taken

1. Reviewed the repository, prior module submissions and recorded Halyard constraints.
2. Wrote seven timed storyboard segments with spoken dialogue, screen instructions and a disclosure stop condition.
3. Checked the example policy question, permission boundary, evaluation gates and proposed sponsor decision against existing artefacts.
4. Prepared three anticipated stakeholder questions and proposed improvements for the timed self-review.

## Commands

```bash
git status --short --branch
git log -8 --oneline --decorate
git tag --list
cat README.md docs/evidence-template.md
cat docs/eval-plan.md
git diff --check
```

## Results

- [Demo script](../demo-script.md)
- [decision] The storyboard is prepared. The timed rehearsal is pending, and Exercise 1 remains open.

| Rehearsal field | Status |
|---|---|
| Review type | Self-review planned |
| Estimated presentation duration | 10 minutes across seven planned segments, including pauses and audience questions |
| Actual rehearsal duration | Pending |
| Question raised 1 | Pending |
| Question raised 2 | Pending |
| Question raised 3 | Pending |
| Changes following rehearsal | Pending |

### Anticipated stakeholder questions and proposed improvements

These are preparation notes. Record questions actually raised and any resulting changes separately after the timed rehearsal.

**1. What happens if Ana's permissions change mid-session?**

The assistant must check current access before every retrieval. Once a revocation takes effect, an active session or follow-up question must never disclose the restricted information again. If access cannot be verified, deny the request.

**Proposed improvement** — In segment 3, repeat Ana’s policy lookup after removing her illustrative access. Show a generic refusal for both the repeat request and a follow-up about the earlier citation. Keep the original [G21 regression](../eval-plan.md#proposed-regression-case-g21) with Priya separate from this example.

**2. How do we know the projected business savings are achievable?**

The £2 net saving per enquiry is hypothetical. We need to compare matched manual and assisted tasks using the same permissions, with independent checks of correctness and time to a verified resolution.

**Proposed improvement** — In segment 1, show the £5 manual assumption alongside £2 for AI operation and £1 for verification. Explain how the [one-week comparison](../eval-plan.md#one-week-business-baseline-experiment) would capture corrections, escalations and failed attempts that could reduce or erase the saving.

**3. What happens if an approved source becomes unavailable?**

If the remaining authorised evidence cannot support an answer, the assistant should withhold the affected guidance and direct the employee to existing support. A failed lookup cannot establish that a policy is absent.

**Proposed improvement** — In segment 4, show a single unavailable source alongside the existing outage example. Explain who receives the operational alert and how the support team would verify the current version, access and citation before restoring the affected lookup. [Readiness checks](../production-readiness-plan.md#readiness-table)

## Observations

The permission boundary is the proposed highest-risk segment. An unexpected disclosure could expose protected metadata and undermine confidence in the solution. The presenter must take the display off screen and stop immediately, preserve only necessary evidence securely and follow the Security escalation route. Rehearsal is needed to practise the screen transitions, generic refusal and stop action and to check timing and questions. This is an anticipated risk. No rehearsal observation has been recorded.

The G01 source, page, version and Ana’s grant remain unverified. The storyboard shows placeholders for them. The Module 04 commercial example supports an illustrative £2 net saving per enquiry. A 9.5-minute saving is unverified.
