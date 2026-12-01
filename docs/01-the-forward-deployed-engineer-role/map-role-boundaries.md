# Map role boundaries

## Goal

Define who is responsible and accountable for the delivery of Ask Halyard and identify how we would manage stakeholder expectations and reduced delivery capacity.

## Steps taken

1. Reviewed the engagement charter and customer requirements.
2. Identified responsible and accountable roles for the five required activities.
3. Created the [role boundaries document](../role-boundaries.md).
4. Identified potential tensions between the Sponsor, Legal and Operations.
5. Defined how the delivery scope could be reduced without compromising security.

## Commands

git status
git add docs/role-boundaries.md docs/01-the-forward-deployed-engineer-role/map-role-boundaries.md
git add docs/01-the-forward-deployed-engineer-role/map-role-boundaries.md
git commit -m "01-the-forward-deployed-engineer-role: map role boundaries"
git push


## Results

[Completed role boundaries document](../role-boundaries.md)

### Self-challenge

Delivery capacity has been reduced by 50%, but the sponsor still expects a useful product to be delivered.

### Response

I would work with the client to identify the department that requires the system most and prioritise documentation based on the most common searches identified through the proposed search-time study, once completed.

Other departments and less frequently accessed documentation would be moved to a later release. Core functionality, permission testing and security requirements would remain in place.

## Observations

Incident response was the hardest activity to assign responsibility and accountability to, as there are multiple roles involved depending on the type of incident.

The FDE would be responsible for investigating and resolving the issue, but Security and Legal may also need to be involved. The Operations Lead would ultimately be accountable for approving the restoration of service, following any required security approval.