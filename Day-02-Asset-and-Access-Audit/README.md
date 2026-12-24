# Day 2 - Healthcare Asset and Access Audit

## Objective

Identify technology assets, review user accounts,
evaluate privileged access and classify critical
healthcare infrastructure.

## Audit Results

| Assessment | Result |
|---|---|
| Computer accounts | 2 enabled |
| Total user accounts | 8 |
| Enabled user accounts | 6 |
| Disabled user accounts | 2 |
| Accounts requiring activity review | 5 |
| Privileged groups reviewed | 4 |
| Unique privileged user identified | 1 |
| Department security groups identified | 3 |

## Asset Classification

| Asset | Classification | Criticality | Owner |
|---|---|---|---|
| DC01 | Restricted | Critical | IT Security |
| CLIENT01 | Confidential | High | Clinical Operations |

## Security Findings

- Five enabled accounts require activity review.
- Administrative privileges are concentrated in
  the Administrator account.
- Department-specific security groups exist.
- Actual department access permissions require
  further validation.
- MFA enforcement requires verification.

## Recommendations

- Conduct periodic user access reviews.
- Validate inactive and test accounts.
- Review privileged account management.
- Verify department-level access permissions.
- Maintain an accurate asset inventory.

## Framework Alignment

- NIST CSF 2.0 ID.AM-01: Hardware inventory
- NIST CSF 2.0 ID.AM-05: Asset prioritization
- NIST CSF 2.0 PR.AA-05: Access permissions
- HIPAA 164.308: Administrative Safeguards
- HIPAA 164.312: Technical Safeguards

## Skills Demonstrated

- IT asset management
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Privileged access auditing
- Risk identification
- Healthcare security governance
- PowerShell

## Assessment Limitations

This is a simulated healthcare environment.
Asset classifications and ownership are proposed.
Unverified controls require additional testing.
No actual patient information is used.
