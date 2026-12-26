# Day 4 - PowerShell HIPAA Security Audit Commands

## Objective

Evaluate technical security safeguards within Meridian Healthcare Group, a simulated healthcare organization.

## 1. Password Security Assessment

```powershell
Get-ADUser -Filter * -Properties PasswordNeverExpires,PasswordNotRequired,Enabled |
Select-Object Name,Enabled,PasswordNeverExpires,PasswordNotRequired |
Format-Table -AutoSize
```

Finding: Administrator password expiration requires review.

## 2. Department Security Group Membership

```powershell
foreach ($Group in @("HR-Staff","Nursing-Staff","IT-Support")) {
    Write-Host "`nGroup: $Group" -ForegroundColor Cyan
    Get-ADGroupMember -Identity $Group -Recursive |
    Select-Object Name,SamAccountName,ObjectClass |
    Format-Table -AutoSize
}
```

Finding: Department-specific security group membership verified.

## 3. Server Automatic Locking

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" |
Select-Object InactivityTimeoutSecs |
Format-List
```

Finding: Inactivity timeout value not returned. Additional policy validation required.

## 4. Security Audit Policies

```powershell
auditpol /get /subcategory:"Logon","Account Lockout","User Account Management","Security Group Management"
```

Finding: Selected security auditing categories enabled.

## 5. BitLocker Encryption Assessment

```powershell
Get-BitLockerVolume |
Select-Object MountPoint,VolumeStatus,ProtectionStatus,EncryptionPercentage,EncryptionMethod
```

Finding: Client volume reports 100% encryption, but BitLocker protection is off.

## 6. Backup Services

```powershell
Get-Service -Name VSS,swprv,wbengine -ErrorAction SilentlyContinue |
Select-Object Name,DisplayName,Status,StartType |
Format-Table -AutoSize
```

Finding: Backup-related services identified. Recovery capability remains unverified.

## 7. Backup History

```powershell
wbadmin get versions
```

Finding: No backup found by the command.

## 8. Shared Folder Inventory

```powershell
Get-SmbShare |
Select-Object Name,Path,Description,Special |
Format-Table -AutoSize
```

Finding: Nursing department network share identified.

## 9. Share Permissions

```powershell
Get-SmbShareAccess -Name "Nursing" |
Select-Object AccountName,AccessControlType,AccessRight |
Format-Table -AutoSize
```

Finding: Nursing-Staff group granted Change permissions.

## 10. NTFS Permissions

```powershell
(Get-Acl -Path "C:\Hospital-lab\Nursing").Access |
Select-Object IdentityReference,FileSystemRights,AccessControlType,IsInherited |
Format-Table -AutoSize
```

Finding: Nursing-Staff group granted Modify permissions.

## 11. Department Access Testing

```powershell
whoami
Get-ChildItem "\\DC01\Nursing"
```

| User | Department | Result |
|---|---|---|
| Michael Carter | Nursing | Access allowed |
| Sarah Johnson | Human Resources | Access denied |
| John Smith | IT Support | Access denied |

Finding: Department-based access restrictions passed the tested scenarios.

## 12. Authorized File Creation

Executed as Michael Carter.

```powershell
whoami
New-Item -Path "\\DC01\Nursing\HIPPA-Audit-Test.txt" -ItemType File
Get-ChildItem "\\DC01\Nursing"
```

Finding: Authorized file creation successful.

## 13. Unauthorized File Creation

Executed as Sarah Johnson.

```powershell
whoami
New-Item -Path "\\DC01\Nursing\Unauthorized-Test.txt" -ItemType File
```

Finding: Unauthorized file creation successfully blocked.

## 14. Workstation Automatic Locking

```powershell
hostname
whoami
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" |
Select-Object InactivityTimeoutSecs |
Format-List
```

Finding: CLIENT01 inactivity timeout value not returned. Further validation required.

## Supporting Audit Evidence

- [Password Security](01-Password-Security.png)
- [Department Group Membership](02-Department-Group-Membership.png)
- [Security Audit Policies](04-Security-Audit-Policies.png)
- [BitLocker Assessment](05-BitLocker-Assessment.png)
- [Backup History](07-Backup-History.png)
- [Share Permissions](09-Share-Permissions.png)
- [Complete Evidence Folder](./)
- [HIPAA Assessment Report](README.md)
- [Risk Register](Risk-Register.md)

## Skills Demonstrated

- HIPAA Security Rule assessment
- PowerShell administration
- Identity and Access Management
- Role-Based Access Control
- Least privilege validation
- SMB and NTFS permission auditing
- Encryption assessment
- Backup and recovery assessment
- Security audit documentation

## Conclusion

Department-based access controls operated as expected during the tested scenarios. Encryption protection, automatic locking, backup recovery and MFA require further investigation.

This independent educational simulation does not establish HIPAA compliance. No actual patient information was used.
