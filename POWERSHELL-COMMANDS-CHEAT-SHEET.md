### *Essential Commands for Windows Automation, Security, and System Administration*

---

## **1. PowerShell Basics**
```
Get-Help
```
Show help for PowerShell.

```
Get-Help <cmdlet> -Full
```
Detailed help.

```
Get-Command
```
List all available cmdlets.

```
Get-Module -ListAvailable
```
List modules installed.

```
Get-Alias
```
Show command aliases.

---

## **2. System Information**
```
Get-ComputerInfo
```
Full system details.

```
Get-Process
```
List running processes.

```
Get-Service
```
List services.

```
Get-HotFix
```
List installed updates.

```
Get-WmiObject Win32_OperatingSystem
```
OS information.

---

## **3. File & Directory Management**
```
Get-ChildItem
```
List files/directories.

```
Set-Location <path>
```
Change directory.

```
Copy-Item <src> <dest>
Move-Item <src> <dest>
Remove-Item <path>
```
Copy, move, delete.

```
New-Item -ItemType File -Name file.txt
New-Item -ItemType Directory -Name folder
```
Create files/folders.

---

## **4. Searching & Filtering**
```
Get-ChildItem -Recurse | Where-Object {$_.Name -like "*.log"}
```
Find files recursively.

```
Select-String -Path *.log -Pattern "error"
```
Search inside files.

```
Sort-Object
Group-Object
Measure-Object
```
Sort, group, count.

---

## **5. Networking Commands**
```
Test-Connection <host>
```
Ping alternative.

```
Resolve-DnsName <domain>
```
DNS lookup.

```
Get-NetIPAddress
Get-NetIPConfiguration
```
Network configuration.

```
Get-NetTCPConnection
```
Active TCP connections.

```
Get-NetFirewallRule
```
List firewall rules.

---

## **6. User & Access Management**
```
Get-LocalUser
Get-LocalGroup
```
List users/groups.

```
New-LocalUser -Name user
Remove-LocalUser -Name user
```
Create/delete users.

```
Add-LocalGroupMember -Group "Administrators" -Member user
```
Add user to group.

```
Get-LocalUser | Where-Object {$_.Enabled -eq $false}
```
Find disabled accounts.

---

## **7. Security & Defender**
```
Get-MpComputerStatus
```
Defender status.

```
Get-MpThreat
```
List detected threats.

```
Start-MpScan -ScanType FullScan
```
Run full scan.

```
Set-MpPreference -DisableRealtimeMonitoring $true
```
Toggle real-time protection.

---

## **8. Logs & Event Analysis**
```
Get-EventLog -LogName Security -Newest 50
```
View recent security logs.

```
Get-WinEvent -LogName Security | Where-Object {$_.Id -eq 4625}
```
Failed logons.

```
Get-WinEvent -FilterHashtable @{LogName="System"; Id=7036}
```
Service state changes.

```
Get-WinEvent -ListLog *
```
List all logs.

---

## **9. Process & Task Management**
```
Get-Process
Stop-Process -Name <name>
Stop-Process -Id <PID>
```
Manage processes.

```
Get-ScheduledTask
Register-ScheduledTask
Unregister-ScheduledTask
```
Manage scheduled tasks.

---

## **10. PowerShell Scripting Essentials**
```
# Script header
#!/usr/bin/pwsh

# Variables
$var = "Hello"

# If statement
if ($var -eq "Hello") { Write-Output "Match" }

# Loop
foreach ($i in 1..5) { Write-Output $i }

# Function
function Test-Function { Write-Output "Run" }
```

---

## **11. Useful Shortcuts**
```
Ctrl + C        # Stop command
Ctrl + L        # Clear screen
Up Arrow        # Previous command
Tab             # Autocomplete
history         # Show command history
```

