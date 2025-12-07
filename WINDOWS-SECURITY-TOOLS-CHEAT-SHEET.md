### *Essential Built‑In Tools for Security Analysis, Monitoring, and Incident Response*

---

## **1. System Information & Diagnostics**
```
systeminfo
```
Displays OS version, patches, hardware info.

```
msinfo32
```
Graphical system information viewer.

```
dxdiag
```
DirectX/system diagnostics.

```
winver
```
Windows version popup.

---

## **2. Task & Process Management**
```
tasklist
```
List running processes.

```
taskkill /PID <id> /F
```
Force‑kill a process.

```
taskmgr
```
Open Task Manager.

```
resmon
```
Resource Monitor (CPU, RAM, disk, network).

```
perfmon
```
Performance Monitor (counters, alerts, logs).

---

## **3. Network Security Tools**
```
ipconfig /all
```
Full network configuration.

```
netstat -ano
```
Show active connections + PIDs.

```
tracert <host>
```
Trace route to destination.

```
pathping <host>
```
Advanced traceroute + packet loss.

```
nslookup <domain>
```
DNS lookup tool.

```
arp -a
```
View ARP table.

```
netsh advfirewall firewall show rule name=all
```
List firewall rules.

---

## **4. User, Group & Access Control**
```
whoami
```
Current user identity.

```
whoami /priv
```
List privileges.

```
net user
```
List local users.

```
net localgroup administrators
```
Show admin group members.

```
gpresult /r
```
Show applied Group Policies.

```
secpol.msc
```
Local Security Policy.

```
lusrmgr.msc
```
Local Users and Groups.

---

## **5. File Integrity & Permissions**
```
icacls <file>
```
View/modify file permissions.

```
cipher /w:<dir>
```
Securely wipe free space.

```
takeown /F <file>
```
Take ownership of a file.

```
attrib
```
View or modify file attributes.

---

## **6. Malware & Threat Detection**
```
mrt
```
Microsoft Malicious Software Removal Tool.

```
MpCmdRun.exe -Scan -ScanType 2
```
Run Microsoft Defender full scan.

```
defenderui
```
Open Windows Defender interface.

```
powershell Get-MpThreat
```
List detected threats.

---

## **7. Event Logging & Forensics**
```
eventvwr.msc
```
Event Viewer (logs for security, system, apps).

```
wevtutil qe Security
```
Query Security log.

```
wevtutil el
```
List all event logs.

```
reliability monitor
```
System stability history.

```
wmic qfe list
```
List installed patches.

---

## **8. System Configuration & Hardening**
```
msconfig
```
Startup and boot configuration.

```
gpedit.msc
```
Local Group Policy Editor.

```
services.msc
```
Service management console.

```
regedit
```
Registry Editor.

```
schtasks /query /fo LIST /v
```
List scheduled tasks.

---

## **9. Disk & File Analysis**
```
chkdsk
```
Check disk integrity.

```
sfc /scannow
```
System File Checker (repair system files).

```
DISM /Online /Cleanup-Image /RestoreHealth
```
Repair Windows image.

```
fsutil fsinfo drives
```
List drives.

```
tree <dir>
```
Directory structure view.

---

## **10. PowerShell Security Essentials**
```
Get-Process
Get-Service
Get-EventLog -LogName Security
Get-NetTCPConnection
Get-LocalUser
Get-LocalGroup
Get-MpComputerStatus
```
Core commands for security monitoring.

---

## **11. Useful GUI Security Tools**
- **Windows Defender Security Center**  
  Virus & threat protection, firewall, device security.

- **Windows Firewall with Advanced Security**  
  Inbound/outbound rules, monitoring.

- **Sysinternals Suite**  
  Process Explorer, Autoruns, TCPView, ProcMon.

- **Windows Sandbox**  
  Safe environment for testing.

---
