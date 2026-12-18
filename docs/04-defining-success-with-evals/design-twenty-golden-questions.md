# Design twenty golden questions

## Goal

Define measurable expected behaviour for Ask Halyard before implementation, with reviewable answers, permission boundaries and release criteria.

## Steps taken

1. Reviewed the repository, earlier submissions, data inventory and decomposition memo.
2. Documented the twenty course cases with expected routes, evidence requirements and scoring rules. Marked unconfirmed answers as blocked gold.
3. Wrote detailed records for a grounded answer, a no-leak check and a tool lookup.
4. Added G21 as a separate proposed regression for active-session permission revocation.
5. Defined metric eligibility, coverage reporting, human review and benchmark change management.

## Commands

```bash
rg --files --hidden -g '!.git/**'
git status --short --untracked-files=all
rg --files --hidden --no-ignore -g '!.git/**' -g '*eval*' -g '*golden*' -g 'AGENTS.md'
cat docs/data-inventory.md docs/03-data-and-feasibility-assessment/build-the-data-inventory.md
cat docs/decomposition-memo.md docs/03-data-and-feasibility-assessment/write-the-decomposition-memo.md
```

## Results

[Completed evaluation plan](../eval-plan.md)

The plan defines twenty original cases and one proposed regression. Planned metric coverage is twenty routing decisions, nine retrieval cases, twenty permission checks and ten answer correctness cases. The plan was reviewed as documentation before implementation. No evaluation ran against a functioning AI system.

## Observations

An answer can be factually correct and still fail if Ask Halyard cannot trace it to approved evidence that the user is authorised to see. The sources, fixture grants and expected answers need owner review before the benchmark can be frozen. G21 remains outside the benchmark and can still block release if it exposes a permission leak.
