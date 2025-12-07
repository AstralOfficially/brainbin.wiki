### *Essential Logs, Tools, and Techniques for Security Monitoring & Incident Response*

---

## **1. Key Windows Log Locations**
### **Event Viewer (GUI)**
```
eventvwr.msc
```
Primary interface for viewing Windows logs.

### **Log Categories**
- **Application** — App errors, crashes  
- **System** — OS-level events  
- **Security** — Authentication, authorization, audit logs  
- **Setup** — Installation events  
- **Forwarded Events** — Logs from other systems  

### **Log File Paths**
```
C:\Windows\System32\winevt\Logs\
```

---

## **2. Security Log Essentials**
### **Common Event IDs**
```
4624  Successful logon
4625  Failed logon
4634  Logoff
4648  Logon using explicit credentials
4672  Special privileges assigned
4688  Process creation
4689  Process termination
4720  User account created
4722  User account enabled
4723  Password change attempt
4724  Password reset attempt
4728  User added to privileged group
```

### **High‑Value Indicators**
- Multiple failed logons  
- Logons at unusual hours  
- Logons from unexpected hosts  
- Privilege escalation events  
- New user creation  
- Suspicious process creation  

---

## **3. System Log Essentials**
### **Common Event IDs**
```
6005  Event log service started
6006  Event log service stopped
6008  Unexpected shutdown
7000  Service failed to start
7036  Service state change
```

### **What to Look For**
- Unexpected reboots  
- Service failures  
- Driver issues  
- System instability  

---

## **4. Application Log Essentials**
### **Common Event Types**
- Application crashes  
- .NET runtime errors  
- SQL, IIS, or service‑specific logs  

### **What to Look For**
- Repeated crashes  
- Application‑level authentication failures  
- Errors tied to suspicious processes  

---

## **5. PowerShell Logging**
### **Enable PowerShell Logging**
```
Group Policy → 
Administrative Templates → 
Windows Components → 
Windows PowerShell
```

### **Key Logs**
```
Operational Log:
Applications and Services Logs → 
Microsoft → Windows → PowerShell → Operational
```

### **Important Event IDs**
```
4103  Command executed
4104  Script block logging
4105  Script start
4106  Script end
```

---

## **6. Sysmon (System Monitor)**
*(If installed — highly recommended for security work)*

### **Key Event IDs**
```
1   Process creation
3   Network connection
7   Image loaded
11  File created
12  Registry object created
13  Registry value set
22  DNS query
```

### **Sysmon Log Location**
```
Applications and Services Logs → 
Microsoft → Windows → Sysmon → Operational
```

---

## **7. Useful Log Analysis Commands**
### **Wevtutil (Command‑Line Log Tool)**
```
wevtutil el
```
List all logs.

```
wevtutil qe Security /c:20 /f:text
```
Query last 20 security events.

```
wevtutil cl <logname>
```
Clear a log (requires admin).

---

### **PowerShell Log Queries**
```
Get-EventLog -LogName Security -Newest 50
```

```
Get-WinEvent -LogName Security | Where-Object {$_.Id -eq 4625}
```

```
Get-WinEvent -FilterHashtable @{LogName="Security"; Id=4688}
```

---

## **8. Windows Firewall Logs**
### **Enable Logging**
```
Control Panel → Windows Defender Firewall → Advanced Settings → 
Monitoring → Logging → Customize
```

### **Log File Path**
```
C:\Windows\System32\LogFiles\Firewall\pfirewall.log
```

### **What to Look For**
- Blocked inbound connections  
- Unexpected outbound traffic  
- Port scanning indicators  

---

## **9. Common Indicators of Compromise (IOCs)**
- Repeated failed logons (4625)  
- Privilege escalation (4672)  
- New admin account creation (4720, 4728)  
- Suspicious process creation (4688)  
- Unexpected network connections (Sysmon 3)  
- DNS anomalies (Sysmon 22)  
- Script execution (PowerShell 4104)  

---

## **10. Log Analysis Workflow**
1. **Identify the timeframe**  
2. **Start with Security logs**  
3. **Check System & Application logs**  
4. **Review PowerShell & Sysmon (if available)**  
5. **Correlate events**  
6. **Extract IOCs**  
7. **Document findings**  

---

