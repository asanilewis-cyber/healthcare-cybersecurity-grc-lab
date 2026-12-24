Day 3 - Healthcare Security Risk Register

## Assessment Overview

Organization: Meridian Healthcare Group (Simulated)

Assessment Type: Technical Security Risk Assessment

Asset: DC01 - Windows Server 2025

Objective: Identify, evaluate, prioritize and mitigate cybersecurity risks affecting healthcare infrastructure.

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
| R-011 | Firewall rules not fully validated | 3 | 4 | 12 | High |
| R-012 | Antivirus scan coverage requires review | 2 | 4 | 8 | Medium |
| R-013 | Security patch currency unverified | 4 | 5 | 20 | Critical |
| R-014 | Network service exposure not validated | 3 | 4 | 12 | High |
| R-015 | Security audit coverage gaps | 3 | 5 | 15 | High |
| R-016 | Security log retention adequacy unverified | 3 | 4 | 12 | High |
| R-017 | Data encryption status unverified | 4 | 5 | 20 | Critical |
| R-018 | Backup and recovery capability unverified | 3 | 5 | 15 | High |

## Corrective Action Plan

| Risk ID | Recommended Action | Owner | Target | Status |
|---|---|---|---|---|
| R-011 | Validate effective firewall rules | Network Security | 15 days | Open |
| R-012 | Review antivirus scan schedules and history | IT Security | 30 days | Open |
| R-013 | Validate missing updates and patch compliance | Systems Administrator | 7 days | Open |
| R-014 | Validate listening services and required ports | Network Security | 15 days | Open |
| R-015 | Review and improve audit policy coverage | IT Security | 15 days | Open |
| R-016 | Establish log retention requirements | Security Operations | 30 days | Open |
| R-017 | Verify encryption and evaluate BitLocker deployment | IT Security | 7 days | Open |
| R-018 | Establish backup procedures and test recovery | IT Operations | 15 days | Open |

## Existing Security Controls

- Windows Firewall enabled across all profiles.
- Microsoft Defender Antivirus enabled.
- Real-time malware protection enabled.
- Behavior monitoring enabled.
- Security event logging enabled.
- Successful logon and privileged logon events observed.
- Security log maximum size configured to 128 MB.

## Potential Business Impact

- Unauthorized access to healthcare systems.
- Exposure of electronic protected health information (ePHI).
- Ransomware and malware infections.
- Loss of critical healthcare information.
- Disruption of patient care.
- Regulatory and financial exposure.
- Loss of patient trust.

## Framework Alignment

- HIPAA 164.308 - Administrative Safeguards
- HIPAA 164.312 - Technical Safeguards
- NIST CSF 2.0 ID.RA - Risk Assessment
- NIST CSF 2.0 PR.DS - Data Security
- NIST CSF 2.0 PR.PS - Platform Security
- NIST CSF 2.0 DE.CM - Continuous Monitoring
- NIST CSF 2.0 RC.RP - Incident Recovery Plan Execution

## Supporting Audit Evidence

- [Firewall Assessment](01-Firewall-Assessment.png)
- [Antivirus Assessment](02-Antivirus-Assessment.png)
- [Patch Assessment](03-Patch-Assessment.png)
- [Network Port Assessment](04-Network-Port-Assessment.png)
- [Audit Policy](05A-Audit-Policy.png)
- [Audit Policy Continued](05B-Audit-Policy.png)
- [Security Log Retention](07-Security-Log-Retention.png)
- [BitLocker Feature](08B-BitLocker-Feature.png)
- [Encryption Verification](08C-Encryption-Verification.png)
- [Backup Feature](09A-Backup-Feature.png)
- [Backup Console](09B-Server-Backup-History.png)
- [PowerShell Documentation](PowerShell-Commands.md)

## Assessment Limitations

Risk ratings, assigned owners and remediation deadlines are proposed for this educational simulation.

Unverified controls are not confirmed deficiencies.

Alternative encryption and backup solutions require further investigation.

Security event screenshot upload remains pending.

No actual patient information is used.

This assessment does not establish HIPAA compliance.

## Conclusion

Eight preliminary risks were documented and prioritized.

Corrective actions were proposed to strengthen healthcare infrastructure security, reduce operational risk and improve audit readiness.
