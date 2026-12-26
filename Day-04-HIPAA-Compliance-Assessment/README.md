# Day 4 - HIPAA Security Compliance Assessment

## Objective

Evaluate HIPAA Security Rule safeguards within Meridian Healthcare Group, a simulated healthcare organization.

## Assessment Scope

- Administrative safeguards
- Physical safeguards
- Technical safeguards
- Identity and access management
- Role-based access control
- Encryption
- Backup and disaster recovery
- Automatic session locking
- Security audit controls

## HIPAA Control Assessment Matrix

| Security Control | HIPAA Reference | Finding | Status |
|---|---|---|---|
| Unique User Identification | 164.312(a)(2)(i) | Individual domain accounts verified | Verified |
| Access Control | 164.312(a)(1) | Nursing access restricted by department | Passed tested scenarios |
| Authorized File Creation | 164.312(a)(1) | Nursing employee created test file | Passed |
| Unauthorized File Creation | 164.312(a)(1) | HR employee denied file creation | Passed |
| Automatic Logoff | 164.312(a)(2)(iii) | Workstation inactivity setting not configured | Further review required |
| Encryption | 164.312(a)(2)(iv) | Client volume encrypted but BitLocker protection off | Review required |
| Audit Controls | 164.312(b) | Selected security audit policies enabled | Partially verified |
| Data Backup | 164.308(a)(7)(ii)(A) | Recovery capability not demonstrated | Unverified |
| Person or Entity Authentication | 164.312(d) | Domain authentication verified; MFA unverified | Partially verified |
| Workstation Security | 164.310(c) | Automatic locking requires further assessment | Partially assessed |

## Access Control Testing

| Employee | Department | Expected Access | Actual Result |
|---|---|---|---|
| Michael Carter | Nursing | Allow | Passed |
| Sarah Johnson | Human Resources | Deny | Passed |
| John Smith | IT Support | Deny | Passed |

## Security Findings

- Department-based access restrictions successfully enforced in tested scenarios.
- Authorized file creation successfully verified.
- Unauthorized file creation successfully blocked.
- Automatic workstation locking requires further validation.
- BitLocker protection requires investigation.
- Backup and recovery capabilities require validation.
- MFA enforcement remains unverified.

## Skills Demonstrated

- Healthcare cybersecurity governance
- HIPAA Security Rule assessment
- Regulatory control mapping
- Role-based access control
- Least privilege validation
- Security gap analysis
- Audit evidence collection
- PowerShell administration
- Compliance documentation

## Assessment Limitations

This project is an independent educational simulation.

No actual patient information was used.

Physical safeguards and administrative procedures require additional assessment.

Unverified controls are not necessarily absent.

This assessment does not establish HIPAA compliance.

## Conclusion

Technical testing demonstrated effective access restrictions in the tested scenarios. Additional security controls require investigation, remediation planning and validation.
