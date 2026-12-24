# Day 2 - Healthcare Security Risk Register

## Assessment Overview

Organization: Meridian Healthcare Group (Simulated)

Assessment Type: Asset and Identity Access Risk Assessment

Objective: Identify and prioritize risks affecting healthcare
systems, sensitive information and user access.

## Risk Rating Methodology

Risk Score = Likelihood x Impact

Both factors are rated from 1 to 5.

| Score | Severity |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

## Risk Register

| ID | Risk | Likelihood | Impact | Score | Severity |
|---|---|---|---|---|---|
| R-006 | Five enabled accounts require activity review | 3 | 5 | 15 | High |
| R-007 | Administrative privileges concentrated in one account | 3 | 5 | 15 | High |
| R-008 | Department access permissions not validated | 3 | 5 | 15 | High |
| R-009 | MFA enforcement not verified | 4 | 5 | 20 | Critical |
| R-010 | Formal asset inventory maintenance not verified | 3 | 4 | 12 | High |

## Corrective Action Plan

| Risk ID | Recommended Action | Assigned Owner | Target | Status |
|---|---|---|---|---|
| R-006 | Review account activity and disable unnecessary accounts after approval | IT Administrator | 15 days | Open |
| R-007 | Review privileged access and separate administrative duties | IT Security | 30 days | Open |
| R-008 | Validate department permissions and least privilege | Systems Administrator | 30 days | Open |
| R-009 | Verify MFA coverage and implement where appropriate | IT Security | 15 days | Open |
| R-010 | Establish periodic asset inventory reviews | IT Operations | 30 days | Open |

## Existing Security Controls

- Active Directory centralized authentication.
- Department-specific security groups.
- Disabled Guest account.
- Configured password and account lockout policies.
- Identified privileged group membership.
- Preliminary asset classification.

## Potential Business Impact

- Unauthorized access to healthcare systems.
- Exposure of electronic protected health information (ePHI).
- Disruption of clinical operations.
- Regulatory and financial exposure.
- Loss of patient trust.

## Framework Alignment

- HIPAA 164.308 - Administrative Safeguards
- HIPAA 164.312 - Technical Safeguards
- NIST CSF 2.0 ID.AM - Asset Management
- NIST CSF 2.0 ID.RA - Risk Assessment
- NIST CSF 2.0 PR.AA - Identity Management and Access Control

## Supporting Audit Evidence

- [Computer Inventory](01-Healthcare-Computer-Asset-Inventory.png)
- [User Account Audit](02-Healthcare-User-Account-Audit.png)
- [Security Groups](03-Healthcare-Security-Group-Inventory.png)
- [Privileged Access](04-Healthcare-Privileged-Account-Review.png)
- [Asset Classification](05-Healthcare-Asset-Classification.png)
- [PowerShell Documentation](PowerShell-Commands.md)

## Skills Demonstrated

- Governance, Risk and Compliance (GRC)
- Security risk assessment
- Risk register development
- Corrective action planning
- Identity and Access Management (IAM)
- Healthcare security governance
- Audit evidence management

## Assessment Limitations

Risk scores, assigned owners and remediation deadlines
are proposed for this educational simulation.

Unverified controls are not confirmed deficiencies.
Corrective actions remain open pending validation.

No actual patient information is used.

This assessment does not establish HIPAA compliance.
