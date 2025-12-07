### *Essential Tools, Commands, and Techniques for Network Traffic Inspection on Linux*

---

## **1. Core Packet Analysis Tools on Linux**
Linux provides powerful built‑in and open‑source tools for capturing and analyzing network traffic.

### **Command‑Line Tools**
- **tcpdump** — Primary CLI packet capture tool  
- **tshark** — Wireshark’s command‑line engine  
- **ss** — Socket statistics (modern replacement for netstat)  
- **ip** — Interface and routing inspection  
- **iftop / nethogs** — Real‑time bandwidth monitoring  

### **GUI Tools**
- **Wireshark** — Full packet analysis suite  
- **EtherApe** — Visual network graph  

---

## **2. Tcpdump — The Essential Packet Sniffer**
### **Basic Capture**
```
sudo tcpdump
```
Capture all traffic on default interface.

```
sudo tcpdump -i eth0
```
Capture on a specific interface.

### **Capture to File**
```
sudo tcpdump -i eth0 -w capture.pcap
```

### **Read from File**
```
sudo tcpdump -r capture.pcap
```

### **Filter Examples**
```
tcpdump port 80
tcpdump host 192.168.1.10
tcpdump src 10.0.0.5
tcpdump dst 8.8.8.8
tcpdump net 192.168.1.0/24
```

### **Common Protocol Filters**
```
tcpdump tcp
tcpdump udp
tcpdump icmp
tcpdump arp
```

---

## **3. Tshark — Wireshark’s CLI Engine**
### **Basic Capture**
```
sudo tshark -i eth0
```

### **Capture to File**
```
sudo tshark -i eth0 -w capture.pcapng
```

### **Display Filters (Wireshark syntax)**
```
tshark -Y "http"
tshark -Y "dns"
tshark -Y "tcp.flags.syn==1"
```

### **Extract Fields**
```
tshark -r capture.pcap -T fields -e ip.src -e ip.dst
```

---

## **4. Network Interface & Routing Tools**
### **Show Interfaces**
```
ip a
```

### **Show Routes**
```
ip r
```

### **Monitor Interface Traffic**
```
sudo iftop -i eth0
sudo nethogs
```

### **Check ARP Table**
```
ip neigh
```

---

## **5. Socket & Connection Analysis**
### **List Active Connections**
```
ss -tulnp
```

### **Show Listening Ports**
```
ss -ltn
```

### **Show Established Connections**
```
ss -tan state established
```

---

## **6. DNS & Name Resolution Tools**
```
dig example.com
nslookup example.com
host example.com
```

### **Reverse Lookup**
```
dig -x <IP>
```

---

## **7. Packet Analysis Workflow**
1. **Identify the interface**  
   `ip a`  
2. **Capture traffic**  
   `tcpdump -i eth0 -w capture.pcap`  
3. **Analyze in Wireshark or tshark**  
4. **Filter by protocol, IP, or port**  
5. **Identify anomalies**  
6. **Correlate with logs**  
7. **Document findings**  

---

## **8. Common Indicators of Suspicious Traffic**
- Repeated SYN packets (possible scan)  
- DNS queries to unusual domains  
- Unexpected outbound connections  
- High‑volume traffic spikes  
- ARP spoofing patterns  
- ICMP tunneling behavior  

---

## **9. Useful Packet Filters (Tcpdump Style)**
```
port 443
tcp[tcpflags] & tcp-syn != 0
icmp
arp
net 10.0.0.0/8
host 192.168.1.50
```
