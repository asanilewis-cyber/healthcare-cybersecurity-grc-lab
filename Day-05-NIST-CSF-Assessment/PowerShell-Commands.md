# Day 5 - NIST CSF 2.0 PowerShell Audit Commands

## Objective

Document technical security assessment commands, findings, and their relationship to NIST CSF 2.0.

## 1. Active Directory Domain Verification

Computer: DC01

```powershell
Get-ADDomain |
Select-Object DNSRoot,DomainMode,PDCEmulator
```

Purpose: Verify the organization's domain infrastructure.

Finding: adlab.test and DC01 verified.

Simple Explanation: Identify the main computer responsible for managing employee accounts.

NIST Alignment: ID.AM

## 2. Password and Account Lockout Policy

Computer: DC01

```powershell
Get-ADDefaultDomainPasswordPolicy |
Select-Object MinPasswordLength,
ComplexityEnabled,
PasswordHistoryCount,
MaxPasswordAge,
LockoutThreshold,
LockoutDuration,
LockoutObservationWindow |
Format-List
```

Finding:
- Minimum password length: 12 characters
- Complexity enabled
- Password history: 10
- Maximum password age: 90 days
- Lockout threshold: 5 attempts
- Lockout duration: 15 minutes

Simple Explanation: Check the rules that protect employee passwords.

NIST Alignment: PR.AA

## 3. Computer Asset Inventory

Computer: DC01

```powershell
Get-ADComputer -Filter * -Properties OperatingSystem,Enabled,LastLogonDate |
Select-Object Name,OperatingSystem,Enabled,LastLogonDate |
Format-Table -AutoSize
```

Finding: DC01 and CLIENT01 identified.

Simple Explanation: Make a list of computers that belong to the organization.

NIST Alignment: ID.AM

## 4. Software Inventory

```powershell
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*,HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* |
Where-Object {$_.DisplayName} |
Select-Object DisplayName,DisplayVersion,Publisher |
Sort-Object DisplayName |
Format-Table -AutoSize
```

Finding: Microsoft Edge, WebView2 Runtime, Windows compatibility components, and VirtualBox Guest Additions identified.

Simple Explanation: Check which programs are installed.

Limitation: Registry-based inventory may not include every installed application.

NIST Alignment: ID.AM

## 5. User Account Security

Computer: DC01

```powershell
Get-ADUser -Filter * -Properties PasswordNeverExpires,PasswordNotRequired |
Where-Object {$_.Enabled -eq $true} |
Select-Object Name,SamAccountName,PasswordNeverExpires,PasswordNotRequired |
Format-Table -AutoSize
```

Finding: Administrator password expiration exception identified.

Recommendation: Review privileged account password management.

Simple Explanation: Check whether powerful accounts have appropriate password protections.

NIST Alignment: PR.AA

## 6. Microsoft Defender Assessment

```powershell
Get-MpComputerStatus |
Select-Object AMServiceEnabled,
AntivirusEnabled,
RealTimeProtectionEnabled,
BehaviorMonitorEnabled,
AntivirusSignatureLastUpdated,
QuickScanAge |
Format-List
```

Finding: Antivirus, real-time protection, and behavior monitoring enabled.

Simple Explanation: Make sure the computer's security guard is working.

NIST Alignment: PR.PS

## 7. Windows Firewall Assessment

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
Select-Object Name,Enabled,DefaultInboundAction,DefaultOutboundAction |
Format-Table -AutoSize
```

Finding: Domain, Private, and Public profiles enabled. Default inbound traffic blocked.

Simple Explanation: Check that the computer's security doors are locked.

NIST Alignment: PR.PS

## 8. Security Event Monitoring

Computer: DC01

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID = 4624,4625,4672,4740
} -MaxEvents 30 |
Select-Object TimeCreated,Id,LevelDisplayName |
Format-Table -AutoSize
```

Event ID Reference:
- 4624: Successful logon
- 4625: Failed logon
- 4672: Special privileges assigned
- 4740: Account locked out

Finding: Events 4624 and 4672 observed in the returned sample.

Simple Explanation: Review the security camera records for computer activity.

NIST Alignment: DE.CM

## 9. Security Log Retention

```powershell
Get-WinEvent -ListLog Security |
Select-Object LogName,IsEnabled,RecordCount,FileSize,MaximumSizeInBytes,LogMode |
Format-List
```

Finding:
- Security logging enabled
- 59,724 records observed
- Maximum size: 128 MB
- Circular retention enabled

Risk: Older records may be overwritten.

Simple Explanation: Check how much security history the computer can remember.

NIST Alignment: PR.PS

## 10. Failed Logon Investigation

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    ID = 4625
} -MaxEvents 10 |
Select-Object TimeCreated,Id,Message |
Format-List
```

Finding: Failed authentication events identified, including incorrect password and Kerberos time-related errors.

Limitation: Failed logons do not independently prove malicious activity.

Simple Explanation: Investigate why someone could not sign in.

NIST Alignment: DE.AE and RS.AN

## 11. Time Synchronization Status

```powershell
w32tm /query /status
```

Finding: Free-running system clock observed.

Risk: Trusted external time synchronization remains unverified.

Simple Explanation: Check whether the computer's clock is receiving accurate time.

## 12. Windows Time Configuration

```powershell
w32tm /query /configuration
```

Finding: Windows Time configuration reviewed. NT5DS synchronization type observed.

Simple Explanation: Check the rules the computer uses to set its clock.

## 13. Time Synchronization Testing

```powershell
w32tm /stripchart /computer:DC01.adlab.test /samples:5 /dataonly
```

Finding: Five samples showed clock differences of approximately one millisecond or less.

Limitation: This does not establish synchronization with a trusted external time source.

Simple Explanation: Compare two clocks to see how closely they match.

## 14. Windows Server Backup Assessment

Computer: DC01

```powershell
Get-WindowsFeature Windows-Server-Backup |
Select-Object DisplayName,Name,InstallState |
Format-Table -AutoSize
```

Finding: Windows Server Backup feature available but not installed.

Simple Explanation: Check whether the server has its built-in backup tool installed.

NIST Alignment: PR.IR

## 15. Graphical Backup Verification

Computer: DC01

```powershell
wbadmin.msc
```

Finding:
- Windows Server Backup not installed.
- Azure backup not configured.
- Alternative backup capabilities unverified.

Simple Explanation: Check whether copies of important information are being saved.

NIST Alignment: PR.IR and RC.RP

## Assessment Limitations

These commands collect technical assessment evidence.

They do not independently establish full NIST CSF 2.0 alignment or HIPAA compliance.

No actual patient information was used.

Corrective actions require implementation and subsequent verification.

## Conclusion

Technical security controls were assessed using PowerShell and Windows administrative tools.

The results support cybersecurity risk identification, security monitoring, corrective action planning, and recovery readiness assessment.
