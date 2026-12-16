# Build the data inventory

## Goal

Identify the sources Ask Halyard needs for its operational policy pilot, establish which sources can be trusted and define what must be validated before release.

## Steps taken

1. Reviewed the README, evidence template and previous module submissions.
2. Used the brief and interview references recorded in the discovery canvas to identify known sources, open questions and proposed stores.
3. Completed the [data inventory](../data-inventory.md) with intended uses, validation status and release criteria.
4. Defined fictional edge cases covering authority, ingestion failures, permissions and deletion.

## Commands

```bash
rg --files --hidden -g '!.git/**'
git status --short
cat README.md docs/evidence-template.md docs/data-inventory.md docs/03-data-and-feasibility-assessment/*.md docs/engagement-charter.md docs/role-boundaries.md docs/discovery*.md docs/0[12]*/*.md docs/decomposition-memo.md
rg --files --hidden --no-ignore -g '!.git/**' -g '*[Bb]rief*' -g '*[Ii]nterview*' -g 'AGENTS.md'
git log --all --name-only --pretty=format: -- docs README.md
```

## Results

The [completed data inventory](../data-inventory.md) has nine source rows and twelve planned edge-case checks. The brief and interview were available as references in the discovery submissions. Live source profiling, sample tests and customer approvals are pending.

## Observations

The first dependency is identifying the current approved handling SOP and confirming who can access it. The pilot cannot proceed without verified authority, complete policy evidence and a working permission check before retrieval.

Source volumes, update cadences, formats, retention rules and the details of Halyard's identity system still need confirmation. The proposed stores and their ownership also need validation. A failed input can be isolated where safe, provided the remaining evidence and permissions still support the affected functionality.
