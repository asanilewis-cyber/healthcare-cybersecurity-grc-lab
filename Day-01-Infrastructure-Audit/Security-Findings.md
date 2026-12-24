# Day 1 - Security Findings and Remediation

## Assessment Overview

Organization: Meridian Healthcare Group (Simulated)

Assessment Type: Initial Security Control Assessment

Objective: Identify potential security risks and recommend corrective actions to protect healthcare information systems.

## Risk Rating Methodology

Risk Score = Likelihood x Impact

Both factors are rated from 1 to 5.

| Score | Severity |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

## Preliminary Risk Register

| ID | Finding | Likelihood | Impact | Score | Severity |
|---|---|---|---|---|---|
| R-001 | Minimum password length of 12 characters | 3 | 4 | 12 | High |
| R-002 | Mandatory password rotation every 90 days | 2 | 3 | 6 | Medium |
| R-003 | Department-level access separation not yet verified | 3 | 5 | 15 | High |
| R-004 | MFA enforcement not yet verified | 4 | 5 | 20 | Critical |
| R-005 | User account access review pending | 3 | 5 | 15 | High |

## Corrective Action Plan

| Risk ID | Recommended Action | Assigned Owner | Target |
|---|---|---|---|
| R-001 | Review password length against current NIST guidance | IT Security | 30 days |
| R-002 | Review rotation requirements and compromised-password procedures | GRC Analyst | 30 days |
| R-003 | Review security groups and department access permissions | Systems Administrator | 30 days |
| R-004 | Verify MFA coverage and identify gaps | IT Security | 15 days |
| R-005 | Conduct user account and privilege audit | IT Administrator | 15 days |

## Existing Security Controls

- Password complexity enabled.
- Account lockout threshold configured.
- Account lockout duration configured.
- Password history enabled.
- Reversible password encryption disabled.

## Potential Business Impact

- Unauthorized access to sensitive healthcare information.
- Exposure of electronic protected health information (ePHI).
- Operational disruption.
- Regulatory and financial exposure.
- Loss of patient trust.

## Framework Alignment

- HIPAA 45 CFR 164.308 - Administrative Safeguards
- HIPAA 45 CFR 164.312 - Technical Safeguards
- NIST CSF 2.0 GV.RM - Risk Management Strategy
- NIST CSF 2.0 ID.RA - Risk Assessment
- NIST CSF 2.0 PR.AA - Identity Management and Access Control

## Supporting Audit Evidence

- [Password Policy](05-Password-Policy.png)
- [Organizational Units](04-OU-Inventory.png)
- [PowerShell Audit Documentation](PowerShell-Commands.md)

## Assessment Limitations

Risk ratings are preliminary estimates for educational purposes.

Unverified controls are not confirmed security deficiencies. Additional testing is required.

All corrective actions are proposed and remain open.

## Conclusion

The initial assessment established a security baseline and identified areas requiring further investigation.

Future assessments will validate control effectiveness, refine risk ratings and document remediation activities.
