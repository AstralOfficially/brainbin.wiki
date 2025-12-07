### *Built‑in Tools & Techniques for Network Traffic Inspection on Windows*

---

## **1. Key Built‑In Tools for Packet & Network Analysis**
Windows includes several native tools useful for traffic inspection, troubleshooting, and security analysis.

### **Packet Capture Tools**
- **Packet Monitor (pktmon.exe)** — Built‑in packet sniffer (Windows 10+)
- **Netsh Trace** — Advanced network tracing
- **Message Analyzer (legacy)** — Deep protocol analysis (replaced by pktmon)

### **Network Inspection Tools**
- **netstat** — Active connections, ports, and PIDs  
- **ipconfig** — Interface configuration  
- **arp** — ARP table  
- **nslookup** — DNS queries  
- **tracert / pathping** — Route tracing and latency  
- **PowerShell networking cmdlets** — Modern replacements for legacy tools  

---

## **2. Packet Monitor (pktmon) — Windows Built‑In Packet Sniffer**
```
pktmon
```
Shows help menu.

```
pktmon start --etw -p 0
```
Start real‑time packet capture.

```
pktmon stop
```
Stop capture.

```
pktmon format PktMon.etl -o capture.txt
```
Convert ETL to readable text.

```
pktmon pcapng PktMon.etl -o capture.pcapng
```
Convert to PCAPNG for Wireshark.

---

## **3. Netsh Trace — Deep Network Tracing**
```
netsh trace start capture=yes tracefile=capture.etl
```
Start full network trace.

```
netsh trace stop
```
Stop trace and save file.

```
netsh trace show scenarios
```
List available trace scenarios.

**Common scenarios:**
```
netsh trace start scenario=NetConnection
netsh trace start scenario=InternetClient
netsh trace start scenario=LAN
```

---

## **4. Netstat — Connection & Port Analysis**
```
netstat -ano
```
Show all connections + PIDs.

```
netstat -anob
```
Show connections + owning process (admin required).

```
netstat -e
```
Ethernet statistics.

```
netstat -s
```
Protocol statistics (TCP/UDP/ICMP).

---

## **5. PowerShell for Packet & Network Insight**
```
Get-NetTCPConnection
```
List TCP connections.

```
Get-NetUDPEndpoint
```
List UDP listeners.

```
Get-NetAdapter
```
Show network adapters.

```
Get-NetIPAddress
```
Show IP configuration.

```
Get-DnsClientCache
```
View DNS cache.

```
Resolve-DnsName <domain>
```
Modern DNS lookup.

---

## **6. ARP, Routing & Interface Analysis**
```
arp -a
```
View ARP table.

```
route print
```
Show routing table.

```
ipconfig /all
```
Full interface details.

```
ipconfig /displaydns
```
DNS resolver cache.

---

## **7. Traffic Path & Latency Tools**
```
tracert <host>
```
Trace route to destination.

```
pathping <host>
```
Trace + packet loss analysis.

```
ping <host>
```
Connectivity + latency.

---

## **8. DNS & Name Resolution Tools**
```
nslookup <domain>
```
Basic DNS lookup.

```
nslookup
> server <dns-ip>
> set type=ANY
```
Advanced DNS queries.

```
Resolve-DnsName <domain>
```
PowerShell DNS resolver.

---

## **9. Windows Firewall Logging**
```
wf.msc
```
Open Windows Firewall with Advanced Security.

**Enable firewall logging:**
```
Control Panel → Windows Defender Firewall → Advanced Settings → 
Monitoring → Logging → Customize
```

**Log file location:**
```
C:\Windows\System32\LogFiles\Firewall\pfirewall.log
```

---

## **10. Sysinternals Tools for Network & Packet Insight**
### **TCPView**
Real‑time view of TCP/UDP connections.

### **Process Monitor (ProcMon)**
Track network‑related system calls.

### **Process Explorer**
Identify which processes own network connections.

### **PsPing**
Advanced ping and latency testing.

---

## **11. Common Packet Analysis Use Cases**
### **Identify suspicious outbound connections**
```
netstat -ano | findstr ESTABLISHED
```

### **Check for malware beaconing**
```
Get-NetTCPConnection | Where-Object {$_.State -eq "Established"}
```

### **Analyze DNS anomalies**
```
ipconfig /displaydns
Resolve-DnsName <domain>
```

### **Capture packets for Wireshark**
```
pktmon pcapng PktMon.etl -o capture.pcapng
```

---
