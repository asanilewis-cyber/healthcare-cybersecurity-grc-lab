# Day 3 - Healthcare Security Risk Assessment

## Objective

Evaluate technical security controls and identify cybersecurity risks within Meridian Healthcare Group, a simulated healthcare organization.

## Assessment Scope

- Windows Firewall
- Microsoft Defender Antivirus
- Security patch management
- Network ports and services
- Security audit policies
- Security event monitoring
- Security log retention
- Data encryption
- Backup and disaster recovery

## Assessment Results

| Security Control | Finding | Status |
|---|---|---|
| Windows Firewall | All three profiles enabled | Enabled |
| Microsoft Defender | Real-time protection enabled | Enabled |
| Security Updates | Latest listed hotfix January 14, 2026 | Review required |
| Network Ports | Active listening ports identified | Review required |
| Audit Policies | Several categories not enabled | Improvement recommended |
| Security Monitoring | Events 4624 and 4672 observed | Verified |
| Security Log | 128 MB maximum, circular retention | Review recommended |
| BitLocker | Feature not installed | Encryption unverified |
| Windows Server Backup | Not installed | Risk identified |
| Azure Backup | Not configured | Risk identified |

## Potential Business Impact

- Unauthorized system access
- Exposure of sensitive healthcare information
- Ransomware infections
- Loss of critical healthcare data
- Disruption of clinical operations
- Regulatory and financial exposure

## Framework Alignment

- HIPAA 164.308 - Administrative Safeguards
- HIPAA 164.312 - Technical Safeguards
- NIST CSF 2.0 ID.RA - Risk Assessment
- NIST CSF 2.0 PR.DS - Data Security
- NIST CSF 2.0 PR.PS - Platform Security
- NIST CSF 2.0 DE.CM - Continuous Monitoring
- NIST CSF 2.0 RC.RP - Incident Recovery Plan Execution

## Skills Demonstrated

- Governance, Risk and Compliance (GRC)
- Cybersecurity risk assessment
- Technical security control auditing
- Vulnerability identification
- Endpoint security assessment
- Security event analysis
- Audit evidence collection
- Disaster recovery assessment
- PowerShell administration

## Assessment Limitations

Alternative encryption and backup solutions remain unverified. Installed hotfix history alone does not establish patch compliance.

This is an educational simulation. No actual patient information is used. This assessment does not establish HIPAA compliance.

## Conclusion

The assessment identified existing protective controls and areas requiring further investigation, risk mitigation and corrective action planning.
