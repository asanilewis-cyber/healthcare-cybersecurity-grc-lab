# Day 5 - NIST CSF 2.0 Risk Register

## Assessment Overview

Organization: Meridian Healthcare Group (Simulated)

Assessment Date: December 29, 2026

Framework: NIST CSF 2.0

Objective: Identify, prioritize, and recommend corrective actions for cybersecurity risks.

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

| Risk ID | Risk Description | Likelihood | Impact | Score | Severity |
|---|---|---|---|---|---|
| R-021 | Privileged password management requires review | 3 | 5 | 15 | High |
| R-022 | Security log retention adequacy unverified | 3 | 4 | 12 | High |
| R-023 | Trusted external time source unverified | 4 | 4 | 16 | High |
| R-024 | Failed authentication events require investigation | 3 | 4 | 12 | High |
| R-025 | Backup and restoration capability unverified | 4 | 5 | 20 | Critical |
| R-026 | Incident response execution unverified | 3 | 5 | 15 | High |

## Corrective Action Plan

| Risk ID | Recommended Action | Proposed Owner | Target | Status |
|---|---|---|---|---|
| R-021 | Review privileged account password management | IT Security | 14 days | Open |
| R-022 | Evaluate centralized logging and retention | Security Operations | 30 days | Open |
| R-023 | Configure and validate a trusted time source | Systems Administrator | 7 days | Open |
| R-024 | Investigate failed logon events | Security Operations | 7 days | Open |
| R-025 | Establish backups and test restoration | IT Infrastructure | 7 days | Open |
| R-026 | Develop and test incident response procedures | IT Security | 30 days | Open |

## Existing Security Controls

- Active Directory domain infrastructure verified.
- Password complexity enabled.
- Account lockout policy configured.
- Microsoft Defender protection enabled.
- Windows Firewall enabled.
- Security event logging operational.
- Hardware and software inventory collected.

## Framework Alignment

- GV.RM - Risk Management Strategy
- ID.RA - Risk Assessment
- PR.AA - Identity Management, Authentication and Access Control
- PR.PS - Platform Security
- PR.IR - Technology Infrastructure Resilience
- DE.CM - Continuous Monitoring
- DE.AE - Adverse Event Analysis
- RS.AN - Incident Analysis
- RC.RP - Incident Recovery Plan Execution

## Simple Learning Summary

A risk register helps an organization decide which security problems should be fixed first.

A corrective action plan explains how to fix those problems.

A risk owner is the person responsible for making sure the problem is addressed.

## Assessment Limitations

Risk scores, owners, and deadlines are proposed for this educational simulation.

Previously identified risks must be reconciled with earlier risk registers to avoid duplication.

Unverified controls are not necessarily absent.

Failed logon events do not establish a cyberattack.

No actual patient information was used.

## Conclusion

Priority should be given to validating backup and recovery capabilities, investigating authentication failures, and improving security monitoring.

All corrective actions require implementation and verification before closure.
