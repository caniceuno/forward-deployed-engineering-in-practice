# Role boundaries

# Ask Halyard role boundaries

| Activity | Responsible (does the work) | Accountable (approves) | Status |
|---|---|---|---|
| Discovery | FDE | Sponsor | Approval pending |
| Source approval | FDE prepares the request | Operations Source Owner | Approval pending |
| Deployment | FDE | Customer Operations Lead | Approval pending |
| Incident response | FDE, supported by Security and Legal where required | Customer Operations Lead | Approval pending |
| Acceptance | FDE, QA and SME | Customer Operations Lead | Approval pending |

Customer Security must approve source access and validate security controls before deployment or restoration of service. The Customer Operations Lead retains responsibility for approving production use.

## Tensions

- **Sponsor (Speed):** The sponsor may challenge the Evidence gate to release the product quicker. We can reduce the scope by limiting the information available, but we cannot compromise on permission testing or acceptance criteria. The Sponsor approves scope changes, while Security retains authority over security requirements.

- **Legal (Confidentiality):** Legal may challenge the Decision rights section of the charter. I would request the existing employee roles and permissions and create a table showing what information each role should have access to. I would present this to Operations, Legal and Security for validation, with the Security Lead providing final access approval.

- **Operations (Reliability):** Operations may challenge the Evidence gate if the reliability of the assistant has not been demonstrated. I would create negative test cases covering unavailable sources, missing information and search failures. I would present the results to the Operations Lead for production sign-off.

## Capacity reduction

Core functionality, testing and security requirements cannot be compromised.

I would first speak to the client to identify the department that would benefit most from Ask Halyard and limit the initial release to that department.

Using the results of the proposed search-time study, once completed, I would identify the most common searches and prioritise the documentation required to answer them. Less frequently accessed documentation and other departments would be moved to a later release.

The system must still provide accurate, approved answers with references, and all permission testing and security requirements must remain in place. The reduced scope would require sponsor approval.
