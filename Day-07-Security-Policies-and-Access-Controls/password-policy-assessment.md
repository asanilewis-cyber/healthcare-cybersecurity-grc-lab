# Day 7 - Password Policy Assessment

## Environment
- Server: DC01
- Domain: adlab.test

## Observed Security Configuration

| Security Control | Configuration |
|---|---|
| Password complexity | Enabled |
| Minimum password length | 12 characters |
| Lockout threshold | 5 attempts |
| Lockout duration | 15 minutes |
| Lockout observation window | 15 minutes |
| Password history | 10 passwords |
| Maximum password age | 90 days |
| Minimum password age | 1 day |
| Reversible encryption | Disabled |

## Findings

- Password complexity is enabled.
- Account lockout protection is configured.
- Reversible password encryption is disabled.
- Password length and expiration requirements need
  comparison against an approved security baseline.
- MFA configuration has not been verified.

## Recommendations

- Evaluate password settings against approved standards.
- Validate effective user password policies.
- Verify applicable MFA requirements.
- Document and approve configuration changes.

## Assessment Status

Default domain password policy reviewed using PowerShell.
Compliance determination remains pending.
No security configurations were modified.
