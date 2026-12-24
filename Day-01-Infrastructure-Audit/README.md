# Day 1 - Infrastructure Security Audit

## Audit Objective

Establish an initial security baseline for Meridian Healthcare Group, a fictional healthcare organization.

## Audit Scope

- Windows Server 2025
- Windows 11
- Active Directory
- Domain computer accounts
- Organizational units
- Domain password policy

## Audit Results

| Control | Finding | Status |
|---|---|---|
| Domain Controller | DC01 | Verified |
| Active Directory Domain | adlab.test | Verified |
| Computer Accounts | DC01 and CLIENT01 | Enabled |
| Organizational Units | Domain Controllers and Lab-Users | Verified |
| Password Complexity | Enabled | Verified |
| Minimum Password Length | 12 characters | Review recommended |
| Account Lockout Threshold | 5 attempts | Configured |
| Account Lockout Duration | 15 minutes | Configured |
| Password History | 10 passwords | Configured |
| Password Expiration | 90 days | Review recommended |
| Reversible Encryption | Disabled | Verified |

## GRC Framework Alignment

- HIPAA: 45 CFR 164.308 - Administrative Safeguards
- HIPAA: 45 CFR 164.312 - Technical Safeguards
- NIST CSF 2.0: ID.AM - Asset Management
- NIST CSF 2.0: PR.AA - Identity Management, Authentication and Access Control

## Skills Demonstrated

- Infrastructure auditing
- Security baseline assessment
- Asset identification
- Security control validation
- Audit evidence collection
- PowerShell administration

## Conclusion

Initial infrastructure verification was successful.
Additional security assessments are required before
determining control effectiveness or compliance.

This assessment is part of an educational simulation.
