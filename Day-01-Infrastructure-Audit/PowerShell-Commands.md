# PowerShell Security Audit Commands

## Objective

Collect technical evidence to establish an initial
security baseline for a simulated healthcare organization.

## 1. Server Identification

```powershell
hostname
```

Result: DC01

Purpose: Verify the domain controller identity.

![Server Verification](01-Server-Verification.png)

## 2. Active Directory Domain Verification

```powershell
Get-ADDomain | Select-Object DNSRoot
```

Result: adlab.test

Purpose: Identify the Active Directory domain.

![Domain Verification](02-Domain-Verification.png)

## 3. Computer Asset Inventory

```powershell
Get-ADComputer -Filter * |
Select-Object Name, Enabled
```

Result: DC01 and CLIENT01 are enabled.

Purpose: Identify registered computer accounts.

![Computer Inventory](03-Computer-Inventory.png)

## 4. Organizational Unit Inventory

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name
```

Result: Domain Controllers and Lab-Users.

Purpose: Review the organizational structure.

![OU Inventory](04-OU-Inventory.png)

## 5. Password Security Policy Assessment

```powershell
Get-ADDefaultDomainPasswordPolicy
```

Purpose: Review password requirements, account
lockout settings and authentication controls.

![Password Policy](05-Password-Policy.png)

## GRC Framework Alignment

- NIST CSF 2.0: ID.AM - Asset Management
- NIST CSF 2.0: PR.AA - Identity Management and Access Control
- HIPAA: Administrative and Technical Safeguards

## Conclusion

All five read-only PowerShell commands executed
successfully. Evidence was collected without
modifying the existing security configuration.

This documentation supports a simulated security
assessment and does not establish regulatory compliance.
