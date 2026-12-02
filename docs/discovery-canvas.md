# Ask Halyard discovery canvas

## Users and jobs

- [supplied fact | HF-BRIEF-01] Halyard Freight has approximately 600 employees across Rotterdam, Felixstowe and Singapore.
- [interview claim | HF-INT-01 Q1 | Priya] Sales and Operations staff regularly need to locate current operational guidance when responding to queries.
- [interview claim | HF-INT-01 Q2 | Tom] Employees require accurate answers based on approved policies, with references to the source document.
- [decision] Operations staff will be the initial pilot users, with Sales considered for a later release.

## Current workflow and baseline

- [interview claim | HF-INT-01 Q1 | Priya] Employees may need to search multiple documents and contact colleagues to confirm which policy is current.
- [interview claim | HF-INT-01 Q1 | Priya] A recent lookup took approximately fifteen minutes, but this was not measured.
- [interview claim | HF-INT-01 Q1 | Priya] Several similar queries occur each day.
- [decision] Establish a baseline over one week by asking employees to record the time from receiving a query until obtaining the correct approved answer, including time spent contacting colleagues. Based on HF-INT-01 Q8.
- [decision] Compare equivalent searches using Ask Halyard against the baseline, measuring both completion time and answer accuracy without recording individual staff performance. Based on HF-INT-01 Q8.

## Wrong-answer cost

- [assumption | owner: Tom] An incorrect handling policy could result in a temperature-sensitive shipment being stored at the wrong temperature, making the goods unusable. For example, an insulin shipment could be damaged, resulting in financial losses for Halyard, loss of customer trust and potentially the loss of a contract. Risk identified from HF-INT-01 Q1 and Q2.
- [assumption | owner: Lena] Unauthorised access to confidential legal documents could result in sensitive information being shared externally, including with competitors. This could lead to legal consequences, financial losses and damage to Halyard's reputation. Risk identified from HF-INT-01 Q4 and Q11.
- [assumption | owner: Finance Lead] Providing an incorrect rate card could result in underquoting a customer, leaving Halyard having to absorb the additional cost or request more money from the customer, potentially damaging customer confidence. Risk identified from HF-BRIEF-01 and HF-INT-01 Q6.
- [assumption | owner: Finance Lead] Overquoting could result in customers rejecting quotes and taking their business elsewhere. Repeated instances could also give Halyard a reputation for being overpriced, making it more difficult to attract new customers. Risk identified from HF-BRIEF-01 and HF-INT-01 Q6.

## First slice and exclusions

- [decision] The initial pilot will focus on a single approved operational policy lookup.
- [decision] The pilot will initially be limited to Operations staff.
- [interview claim | HF-INT-01 Q3 | Tom] Tom can identify the current approved handling SOP for the initial pilot.
- [decision] Customer pricing, CRM lookups, historical support tickets, legal advice, shipment modifications and additional integrations will be excluded from the initial pilot.
- [interview claim | HF-INT-01 Q9 | Tom] The system must initially be read-only and must not update shipments or issue credits.
- [supplied fact | HF-BRIEF-01] The sponsor proposes a wider product including an HTTP API and MCP server. Our recommended initial pilot is narrower and excludes these additional interfaces.

### Scope recommendation

I would prioritise operational policy lookups for Operations staff, as the interview has identified this as a recurring problem. Limiting the initial release to one approved policy and one department will allow us to demonstrate business value while reducing complexity. Customer pricing, historical support tickets, legal advice and shipment modifications would remain outside the initial scope.

Customer-specific rate card lookups, such as identifying which rate card applies to account ACME-0042, would require further investigation because they depend on identifying the correct customer account within the CRM, selecting the applicable rate card and retrieving the correct spreadsheet cells. Incorrect pricing could also have significant financial consequences for Halyard, so I would want to establish how this information is maintained and validated before including it in the system.

## Systems and data owners

- [supplied fact | HF-BRIEF-01] The shared drive contains contracts, SOPs, incident reports, rate cards and policies.
- [supplied fact | HF-BRIEF-01] The CRM contains customer accounts, contacts, shipments and opportunities.
- [supplied fact | HF-BRIEF-01] Historical support tickets are available as an additional information source.
- [interview claim | HF-INT-01 Q3 | Tom] Tom can identify the current approved handling SOP, but owners for other policies still need to be identified.
- [interview claim | HF-INT-01 Q3 | Tom] File names and modification dates cannot reliably determine whether a policy is approved.
- [decision] Only the approved operational policy will be included in the initial pilot. Other sources will require further investigation.

## Success hypothesis

- [assumption | owner: Tom] Providing employees with accurate answers from approved policies should reduce the time spent searching for information.
- [assumption | owner: Tom] Ask Halyard should reduce unnecessary interruptions to colleagues when confirming which policy is current.
- [decision] Success will be measured by comparing search times and answer accuracy between the current workflow and Ask Halyard, based on HF-INT-01 Q8.
- [interview claim | HF-INT-01 Q8 | Priya] A response within a few seconds would be desirable, but no formal target has been approved.
- [decision] Improved search times must not come at the expense of accuracy, source references or permission restrictions.
- [decision] If validated search times do not improve and further optimisation is not feasible, reconsider whether the existing system or a simpler automation solution would provide better value before expanding the pilot.

## Constraints and approvals

- [supplied fact | HF-BRIEF-01] No production date, budget or service-level objective has been approved.
- [interview claim | HF-INT-01 Q4 | Lena] Sales employees must not have access to legal documents, including document titles or snippets.
- [interview claim | HF-INT-01 Q5 | Lena] Sending documents to an externally hosted model has not been approved. Data flow, retention and logging requirements must be reviewed first.
- [supplied fact | HF-BRIEF-01] Source owners must approve any sampling of real customer data.
- [interview claim | HF-INT-01 Q11 | Lena] Permission leaks, unapproved external data transfers and unsupported contractual answers are reasons to block a release.
- [interview claim | HF-INT-01 Q10 | Tom] The platform team has not yet agreed to take ownership of the system.

## Questions to validate

- [approval pending] Owner: Tom. Confirm the approved handling SOP and its current version. Evidence: named approver and approved document. Proposed: week 1. Without this, the pilot cannot proceed. Based on HF-INT-01 Q3.
- [approval pending] Owner: Customer Security, supported by Lena. Confirm employee roles and document permissions. Evidence: approved access matrix. Proposed: week 1. Without this, permission boundaries cannot be validated. Based on HF-INT-01 Q4.
- [approval pending] Owner: Lena. Confirm data retention and external data transfer restrictions. Evidence: reviewed data flow and retention policy. Proposed: week 2. This determines which hosting options can be considered. Based on HF-INT-01 Q5.
- [approval pending] Owner: Tom and Priya. Establish the current search-time baseline. Evidence: one week of recorded lookup times and answer correctness. Proposed: week 2. Without this, time savings cannot be demonstrated. Based on HF-INT-01 Q8.
- [approval pending] Owner: Platform Lead. Confirm who will operate the system after handover. Evidence: agreed operational responsibilities and runbook rehearsal. Proposed: week 2. Without this, production handover cannot be approved. Based on HF-INT-01 Q10.