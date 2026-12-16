# Write the decomposition memo

## Goal

Compare ways to improve policy lookup and define the smallest experiment that would show whether permission-aware retrieval adds value over traditional search.

## Steps taken

1. Reviewed the repository structure, README, evidence template, discovery submissions and Exercise 1.
2. Compared search clean-up, permission-aware RAG and fine-tuning on historical support tickets.
3. Defined a two-week experiment with an access matrix, proposed acceptance criteria, work estimates and decision points.
4. Documented the Friday demo and escalation if approved documents are late.

## Commands

```bash
rg --files --hidden -g '!.git/**'
git status --short --untracked-files=all
cat README.md docs/evidence-template.md docs/data-inventory.md docs/decomposition-memo.md docs/03-data-and-feasibility-assessment/*.md
cat docs/engagement-charter.md docs/role-boundaries.md docs/discovery*.md docs/0[12]*/*.md
```

## Results

[Completed decomposition memo](../decomposition-memo.md)

The memo proposes measuring improved traditional search first and proceeding with a bounded RAG experiment only if a material gap remains. The five access states, evaluation questions, timing comparison and targets are planned. No baseline measurement, feasibility test or customer approval was completed.

## Observations

The key feasibility dependency is verifying who can retrieve each approved policy. Synthetic documents can show that the retrieval and citation controls behave as designed in a test environment. Halyard still needs to validate its actual permissions, approve the selected SOPs and assess the results before further investment.
