# Write the engagement charter

## Goal

Define the purpose and scope of Ask Halyard, how we will measure its success and what requirements must be met before releasing it.

## Steps taken

1. Created the GitHub repository and documentation structure.
2. Reviewed the Halyard Freight scenario.
3. Created the [engagement charter](../engagement-charter.md).
4. Defined how we would measure success.
5. Identified testing requirements and release blockers.
6. Responded to a potential sponsor objection.
7. Identified an assumption that requires customer confirmation.

## Commands

git clone https://github.com/caniceuno/forward-deployed-engineering-in-practice.git
git status
git add README.md .gitignore docs/evidence-template.md docs/engagement-charter.md docs/01-the-forward-deployed-engineer-role/write-the-engagement-charter.md
git diff --cached --stat
git commit -m "01-the-forward-deployed-engineer-role: add engagement charter"
git push


## Results

[Completed engagement charter](../engagement-charter.md)

### Sponsor objection

The sponsor wants to release Ask Halyard as soon as possible and asks if we can implement permission restrictions after the initial release to meet the deadline.

### Response

I understand the sponsor wants to get the product released as soon as possible, but releasing without permission restrictions could result in employees accessing confidential information that they shouldn't have access to.

Instead, I would suggest reducing the scope of the initial release by limiting the number of documents and users. Permission testing would still be required, and the release cannot go ahead until we have confirmed that employees can only access information they are authorised to see.

## Observations

The charter entry I am least certain about is the assumption that all current policies have a designated owner.

I would contact the Operations Lead to establish who is responsible for maintaining and approving these policies, and how employees can identify the most recent version of each document.
