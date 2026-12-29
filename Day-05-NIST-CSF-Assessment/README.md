# Day 5 - NIST CSF 2.0 Assessment

## Objective

Evaluate cybersecurity controls within Meridian Healthcare Group, a simulated healthcare organization, using the NIST Cybersecurity Framework 2.0.

## Assessment Date

December 29, 2026

## NIST CSF 2.0 Core Functions

| Function | Purpose |
|---|---|
| Govern (GV) | Establish security rules and responsibilities |
| Identify (ID) | Identify assets and cybersecurity risks |
| Protect (PR) | Protect systems, accounts, and information |
| Detect (DE) | Identify suspicious activity |
| Respond (RS) | Investigate and respond to security incidents |
| Recover (RC) | Restore systems following an incident |

## Technical Assessment Results

| Security Control | Finding | Status |
|---|---|---|
| Active Directory | Domain adlab.test verified | Verified |
| Password Policy | Minimum 12 characters and complexity enabled | Verified |
| Account Lockout | Five failed attempts, 15-minute lockout | Verified |
| Hardware Inventory | DC01 and CLIENT01 identified | Verified |
| Software Inventory | Installed applications inventoried on assessed system | Verified |
| User Account Security | Administrator password configured to never expire | Review Required |
| Microsoft Defender | Antivirus and real-time protection enabled | Verified |
| Windows Firewall | All three firewall profiles enabled | Verified |
| Security Event Monitoring | Successful logons and special privilege events recorded | Verified |
| Security Log Retention | Logging enabled, 128 MB maximum, circular retention | Review Required |
| Failed Logon Investigation | Event ID 4625 identified and examined | Verified |
| Time Synchronization Status | Free-running system clock identified | Review Required |
| Time Service Configuration | Windows Time service configuration examined | Review Required |
| Time Synchronization Testing | Five samples showed approximately 1 ms or less clock difference | Verified |
| Backup and Recovery | Windows Server Backup not installed; Azure backup not configured | Gap Identified |

## NIST CSF 2.0 Control Mapping

| Function | Category | Assessment Activity |
|---|---|---|
| Govern | GV.PO | Security policy review |
| Identify | ID.AM | Hardware and software inventory |
| Identify | ID.RA | Cybersecurity risk identification |
| Protect | PR.AA | Password and account security |
| Protect | PR.PS | Firewall, antivirus, and security logging |
| Detect | DE.CM | Security event monitoring |
| Detect | DE.AE | Failed logon analysis |
| Respond | RS.AN | Preliminary security event investigation |
| Protect | PR.IR | Backup and recovery readiness |
| Recover | RC.RP | Recovery capability review |

## Security Findings

- Active Directory domain infrastructure verified.
- Password complexity and account lockout controls configured.
- Administrator password expiration exception requires review.
- Microsoft Defender real-time protection enabled.
- Windows Firewall enabled across all profiles.
- Security events successfully collected and reviewed.
- Security log retention requires further evaluation.
- Failed logon events identified.
- Kerberos time-related authentication errors observed.
- Trusted external time synchronization remains unverified.
- Windows Server Backup is not installed.
- Alternative backup and recovery capabilities remain unverified.

## Recommended Corrective Actions

- Review privileged account password management.
- Evaluate centralized security logging and retention.
- Configure and validate a trusted time source.
- Investigate authentication failures.
- Establish documented backup procedures.
- Perform backup restoration testing.
- Develop incident response and recovery procedures.

## Potential Business Impact

- Unauthorized access to healthcare systems.
- Loss of sensitive healthcare information.
- Authentication and system availability issues.
- Incomplete security investigation evidence.
- Disruption of clinical operations.
- Regulatory and financial exposure.

## Skills Demonstrated

- NIST CSF 2.0 control mapping
- Governance, Risk, and Compliance (GRC)
- Cybersecurity risk assessment
- Active Directory security auditing
- Identity and Access Management (IAM)
- Hardware and software asset management
- Endpoint security assessment
- Windows Firewall assessment
- Security event log analysis
- Authentication failure investigation
- PowerShell administration
- Time synchronization assessment
- Disaster recovery readiness assessment
- Audit evidence collection
- Corrective action planning

## Simple Learning Summary

Govern: Make the security rules.

Identify: Know what computers and information need protection.

Protect: Lock the doors to keep unauthorized people out.

Detect: Watch for suspicious activity.

Respond: Investigate problems and decide how to stop them.

Recover: Restore systems and information after something goes wrong.

## Assessment Limitations

This project is an independent educational simulation.

No actual patient information was used.

The assessment covers selected NIST CSF 2.0 outcomes, not every framework requirement.

Incident response execution and backup restoration were not demonstrated.

Failed logon events alone do not establish a cyberattack.

## Conclusion

The assessment verified several technical security controls and identified areas requiring additional investigation, remediation, and validation.

The findings support continued cybersecurity risk management and security improvement planning.

## Author

Hasani Lewis

CompTIA Security+

CompTIA A+

ISCET Electronics Technician Levels 1-4
