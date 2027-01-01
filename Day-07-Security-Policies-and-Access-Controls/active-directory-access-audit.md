# Day 7 - Active Directory Access Audit

## Environment
- Server: DC01
- Domain: adlab.test
- Organization: Meridian Healthcare Group (Simulated)

## Audit Results

| Assessment | Result |
|---|---|
| Total user accounts | 8 |
| Enabled accounts | 6 |
| Disabled accounts | 2 |
| Accounts requiring further review | 3 |

## Preliminary Findings

| Finding ID | Account | Observation |
|---|---|---|
| AD-001 | David Wilson | No recorded login for approximately 52 days |
| AD-002 | Test Lockout | Enabled with no recorded login |
| AD-003 | Administrator | Privileged access justification requires review |

## Recommendations

- Verify employment status and business access requirements.
- Review the continued need for testing accounts.
- Validate privileged account authorization.
- Obtain approval before modifying account permissions.

## Assessment Status

Preliminary findings identified.
Further investigation required.
No account configurations were changed.
