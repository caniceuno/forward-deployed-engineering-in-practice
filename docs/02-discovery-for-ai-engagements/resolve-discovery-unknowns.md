# Resolve discovery unknowns

## Goal

Identify outstanding customer requirements and establish what evidence is needed before making decisions about the delivery of Ask Halyard.

## Steps taken

1. Reviewed the discovery canvas, client brief and SME interview.
2. Identified eight areas requiring further customer validation.
3. Created the [discovery question log](../discovery-question-log.md).
4. Assigned proposed owners, evidence requirements and dates to each question.
5. Responded to the sponsor's request to introduce shipment modifications.
6. Challenged the assumption that Ask Halyard would reduce search times.

## Commands

```bash
git status
git add docs/discovery-canvas.md docs/discovery-question-log.md docs/02-discovery-for-ai-engagements/resolve-discovery-unknowns.md
git --no-pager diff --cached --stat
git commit -m "02-discovery-for-ai-engagements: resolve discovery unknowns"
git push
```

## Results

[Completed discovery question log](../discovery-question-log.md)

### Self-review

I challenged the assumption that Ask Halyard would reduce the time employees spend searching for information.

If testing showed that search times had not improved, I would first review the accuracy of the original baseline measurements. I would then investigate why the system is taking so long to provide responses and identify any areas that could be optimised.

If both the baseline measurements and system performance were accurate and no further improvements could be made, I would explain to the client that the AI solution may not be providing the expected value.

I would recommend considering whether the existing system or a simpler automation solution would better meet their requirements.

### Impact on scope

The pilot remains limited to operational policy lookups. Further expansion should not be recommended until the pilot demonstrates sufficient business value through accurate answers and validated search-time comparisons.

### Review checks

- Important claims are referenced against the supplied brief and interview.
- Unconfirmed requirements and conflicting stakeholder expectations remain visible.
- Each discovery question identifies the decision that depends on its answer.

## Observations

Question 1, source authority, would prevent me from proceeding with the pilot if a satisfactory answer could not be provided.

Without knowing which dataset or policy document is current and approved, we would have no reliable source of information for the system to use.

We would also be unable to establish reliable expected results for our testing. Tom would need to confirm the approved handling SOP before the pilot could proceed.