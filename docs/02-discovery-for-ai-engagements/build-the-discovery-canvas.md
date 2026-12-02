# Build the discovery canvas

## Goal

Understand the customer's current workflow, identify business risks and establish a proposed pilot scope using evidence from the supplied client brief and interview.

## Steps taken

1. Reviewed the supplied client brief (HF-BRIEF-01).
2. Reviewed the supplied SME interview (HF-INT-01).
3. Identified interview claims, supplied facts, assumptions and outstanding approvals.
4. Completed all eight sections of the [discovery canvas](../discovery-canvas.md).
5. Recommended an operational policy lookup pilot for Operations staff.
6. Identified why customer-specific rate card lookups require further investigation.
7. Revised the [engagement charter](../engagement-charter.md) based on the interview evidence.

## Commands

```bash
git status
git diff -- docs/engagement-charter.md
git add docs/discovery-canvas.md docs/engagement-charter.md docs/02-discovery-for-ai-engagements/build-the-discovery-canvas.md
git diff --cached --stat
git commit -m "02-discovery-for-ai-engagements: build discovery canvas"
git push
```

## Results

- [Completed discovery canvas](../discovery-canvas.md)
- [Revised engagement charter](../engagement-charter.md)

## Observations

The interview claim I was most tempted to treat as a fact was Priya's estimate of fifteen minutes to complete a search (HF-INT-01 Q1).

This is not reliable enough to be considered a measured fact, as no timer was used and Priya only provided a rough estimate.

The search could have taken considerably longer or shorter than fifteen minutes. Comparing our system against an inaccurate baseline could result in us overselling or underselling the value of the system to the client.

To establish a reliable baseline, I would ask the Operations team to accurately record how long each search takes over one week, from receiving the query until obtaining the correct approved answer. This would allow us to make a more accurate comparison against Ask Halyard using equivalent searches.
