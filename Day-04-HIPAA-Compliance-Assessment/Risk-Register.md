# Day 4 - HIPAA Security Risk Register

## Assessment Overview

Organization: Meridian Healthcare Group (Simulated)

Objective: Identify, prioritize and recommend corrective actions for potential HIPAA security control gaps.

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
| R-019 | Administrator password expiration exception requires review | 3 | 4 | 12 | High |
| R-020 | Workstation automatic locking unverified | 4 | 4 | 16 | High |
| R-021 | Client BitLocker protection off | 4 | 5 | 20 | Critical |
| R-022 | Backup and recovery capability unverified | 4 | 5 | 20 | Critical |
| R-023 | MFA enforcement unverified | 4 | 5 | 20 | Critical |
| R-024 | Security audit coverage requires review | 3 | 4 | 12 | High |

## Corrective Action Plan

| Risk ID | Recommended Action | Owner | Target | Status |
|---|---|---|---|---|
| R-019 | Review privileged account password policy | IT Security | 30 days | Open |
| R-020 | Evaluate and test five-minute automatic locking | Systems Administrator | 15 days | Open |
| R-021 | Investigate BitLocker protection and recovery readiness | IT Security | 7 days | Open |
| R-022 | Establish and test backup recovery procedures | IT Operations | 7 days | Open |
| R-023 | Validate MFA coverage and implementation requirements | IT Security | 15 days | Open |
| R-024 | Review and improve security audit coverage | Security Operations | 30 days | Open |

## Verified Security Controls

- Individual domain user accounts.
- Department-specific security groups.
- Authorized Nursing folder access.
- Unauthorized HR access blocked.
- Unauthorized IT Support access blocked.
- Authorized file creation successful.
- Unauthorized file creation blocked.

## Potential Business Impact

- Unauthorized access to patient information.
- Exposure of electronic protected health information (ePHI).
- Loss of sensitive healthcare data.
- Disruption of clinical operations.
- Regulatory and financial exposure.

## Framework Alignment

- HIPAA 45 CFR 164.308 - Administrative Safeguards
- HIPAA 45 CFR 164.310 - Physical Safeguards
- HIPAA 45 CFR 164.312 - Technical Safeguards
- NIST CSF 2.0 ID.RA - Risk Assessment
- NIST CSF 2.0 PR.AA - Identity Management and Access Control
- NIST CSF 2.0 PR.DS - Data Security

## Skills Demonstrated

- HIPAA security risk assessment
- Regulatory control mapping
- Risk register development
- Corrective action planning
- Risk prioritization
- Healthcare security governance

## Assessment Limitations

Risk ratings, owners and deadlines are proposed for this educational simulation.

Previously identified risks are reassessed here and should be reconciled with earlier risk registers.

Unverified controls are not necessarily absent.

No actual patient information was used.

This assessment does not establish HIPAA compliance.

## Conclusion

Six risk areas were documented for further investigation and corrective action. Remediation remains open pending implementation and validation.
