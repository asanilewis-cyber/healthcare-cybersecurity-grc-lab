# Day 2 - PowerShell Security Audit Commands

## Objective

Collect technical audit evidence supporting healthcare
asset management, identity governance and access control.

## 1. Computer Asset Inventory

```powershell
Get-ADComputer -Filter * -Properties OperatingSystem,LastLogonDate |
Select-Object Name,OperatingSystem,Enabled,LastLogonDate |
Format-Table -AutoSize
```

Result: Two enabled computer accounts identified.

![Computer Asset Inventory](01-Healthcare-Computer-Asset-Inventory.png)

## 2. User Account Audit

```powershell
Get-ADUser -Filter * -Properties LastLogonDate,PasswordLastSet |
Select-Object Name,SamAccountName,Enabled,LastLogonDate,PasswordLastSet |
Format-Table -AutoSize
```

Results:
- 8 total accounts.
- 6 enabled accounts.
- 2 disabled accounts.
- 5 accounts requiring activity review.

![User Account Audit](02-Healthcare-User-Account-Audit.png)

## 3. Security Group Inventory

```powershell
Get-ADGroup -Filter * |
Select-Object Name,GroupCategory,GroupScope |
Sort-Object Name |
Format-Table -AutoSize
```

Department-specific groups identified:
- HR-Staff
- Nursing-Staff
- IT-Support

Actual access permissions require further testing.

![Security Group Inventory](03-Healthcare-Security-Group-Inventory.png)

## 4. Privileged Account Review

```powershell
$Groups = "Domain Admins","Enterprise Admins","Schema Admins","Administrators"

foreach ($Group in $Groups) {
    Write-Host "`nGroup: $Group" -ForegroundColor Cyan
    Get-ADGroupMember -Identity $Group -Recursive |
    Select-Object Name,SamAccountName,ObjectClass |
    Format-Table -AutoSize
}
```

Result: Administrator was the only user identified
across the four reviewed privileged groups.

![Privileged Account Review](04-Healthcare-Privileged-Account-Review.png)

## 5. Healthcare Asset Classification

```powershell
$Assets = @(
    [PSCustomObject]@{
        Asset = "DC01"
        Function = "Identity and Authentication"
        Classification = "Restricted"
        Criticality = "Critical"
        Owner = "IT Security"
    }
    [PSCustomObject]@{
        Asset = "CLIENT01"
        Function = "Clinical Workstation"
        Classification = "Confidential"
        Criticality = "High"
        Owner = "Clinical Operations"
    }
)

$Assets | Format-Table -AutoSize
```

Result: Two assets classified using simulated
healthcare business requirements.

![Asset Classification](05-Healthcare-Asset-Classification.png)

## Framework Alignment

- NIST CSF 2.0 ID.AM-01: Hardware Inventory
- NIST CSF 2.0 ID.AM-05: Asset Prioritization
- NIST CSF 2.0 PR.AA-05: Access Permissions
- HIPAA 164.308: Administrative Safeguards
- HIPAA 164.312: Technical Safeguards

## Conclusion

Five assessments were successfully performed and
documented without modifying system security settings.

Asset classifications are simulated assignments.
Unverified controls require additional testing.
This assessment does not establish HIPAA compliance.
