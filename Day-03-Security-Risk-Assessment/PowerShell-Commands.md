# Day 3 - PowerShell Security Audit Commands

## Objective

Document technical security assessment commands for the simulated Meridian Healthcare Group.

## 1. Windows Firewall Assessment

```powershell
Get-NetFirewallProfile |
Select-Object Name,Enabled,DefaultInboundAction,DefaultOutboundAction |
Format-Table -AutoSize
```

Finding: All three firewall profiles enabled.
Effective traffic rules require further verification.

[Audit Evidence](01-Firewall-Assessment.png)

## 2. Antivirus Assessment

```powershell
Get-MpComputerStatus
```

Purpose: Evaluate Microsoft Defender protection.

[Audit Evidence](02-Antivirus-Assessment.png)

## 3. Security Patch Assessment

```powershell
Get-HotFix |
Sort-Object InstalledOn -Descending |
Select-Object -First 10 HotFixID,Description,InstalledOn |
Format-Table -AutoSize
```

Finding: Latest listed hotfix dated January 14, 2026.
Patch compliance requires further verification.

[Audit Evidence](03-Patch-Assessment.png)

## 4. Network Port Assessment

```powershell
Get-NetTCPConnection -State Listen
```

Purpose: Identify listening TCP ports and potential exposure.

[Audit Evidence](04-Network-Port-Assessment.png)

## 5. Security Audit Policies

```powershell
auditpol /get /category:*
```

Finding: Several audit categories require review.

[Evidence A](05A-Audit-Policy.png)

[Evidence B](05B-Audit-Policy.png)

## 6. Security Event Monitoring

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID = 4624,4672
} -MaxEvents 20
```

Purpose: Review successful logons and special privileges.

Evidence screenshot pending.

## 7. Security Log Retention

```powershell
Get-WinEvent -ListLog Security |
Select-Object LogName,IsEnabled,RecordCount,
FileSize,MaximumSizeInBytes,LogMode,LogFilePath |
Format-List
```

Finding: Security logging enabled with a 128 MB
maximum size and circular retention.

[Audit Evidence](07-Security-Log-Retention.png)

## 8. Encryption Assessment

```powershell
Get-BitLockerVolume

Get-WindowsFeature *BitLocker* |
Select-Object DisplayName,Name,InstallState |
Format-Table -AutoSize

manage-bde -status
```

Finding: BitLocker feature not installed.
Encryption status remains unverified.

[Evidence A](08A-BitLocker-Assessment.png)

[Evidence B](08B-BitLocker-Feature.png)

[Evidence C](08C-Encryption-Verification.png)

## 9. Backup and Disaster Recovery

```powershell
Get-WindowsFeature Windows-Server-Backup |
Select-Object DisplayName,Name,InstallState |
Format-Table -AutoSize
```

Finding: Windows Server Backup is not installed.
Azure Backup is not configured.
Alternative backup solutions remain unverified.

[Evidence A](09A-Backup-Feature.png)

[Evidence B](09B-Server-Backup-History.png)

## Conclusion

The assessment identified security controls,
potential deficiencies, and areas requiring
additional investigation and remediation.

This document includes representative audit
commands and supporting evidence from an
educational healthcare cybersecurity simulation.
