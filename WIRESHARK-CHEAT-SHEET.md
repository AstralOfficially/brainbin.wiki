# **WIRESHARK CHEAT SHEET**
### *Essential Filters, Flags, and Tools for Network Analysis*

---

## **1. Filter Syntax**
```
==     equals
!=     not equal
&&     and
||     or
!      not
contains     substring match
matches      regex match
```

---

## **2. Common Display Filters**
```
ip
tcp
udp
icmp
dns
http
tls
```

---

## **3. IP Filters**
```
ip.addr == 192.168.1.10
ip.src == 192.168.1.10
ip.dst == 192.168.1.10
ip.addr != 10.0.0.5
```

---

## **4. Port Filters**
```
tcp.port == 80
tcp.srcport == 443
tcp.dstport == 22
udp.port == 53
```

---

## **5. TCP Flag Filters**
```
tcp.flags.syn == 1
tcp.flags.ack == 1
tcp.flags.fin == 1
tcp.flags.reset == 1
tcp.flags.push == 1

tcp.flags.syn == 1 && tcp.flags.ack == 0     # SYN only
tcp.flags.syn == 1 && tcp.flags.ack == 1     # SYN/ACK
```

---

## **6. HTTP Filters**
```
http.request
http.response
http.host == "example.com"
http.request.method == "GET"
http.request.method == "POST"
```

---

## **7. DNS Filters**
```
dns
dns.qry.name == "example.com"
dns.flags.response == 1
dns.flags.rcode != 0
```

---

## **8. TLS/SSL Filters**
```
tls
tls.handshake
tls.record.version == 0x0303     # TLS 1.2
tls.record.version == 0x0304     # TLS 1.3
tcp.port == 443
```

---

## **9. MAC & ARP Filters**
```
eth.addr == aa:bb:cc:dd:ee:ff
arp
arp.opcode == 1     # Request
arp.opcode == 2     # Reply
```

---

## **10. Wireless Filters**
```
wlan
wlan.fc.type_subtype == 0x08     # Beacon frames
wlan.ssid == "MyNetwork"
```

---

## **11. Follow Stream Tools**
- Right‑click packet → **Follow → TCP Stream**  
- Right‑click packet → **Follow → UDP Stream**  
- Right‑click packet → **Follow → TLS Stream**

---

## **12. Built‑In Coloring Rules**
- TCP SYN → light red  
- TCP RST → black/red  
- HTTP → green  
- DNS → light blue  
- ICMP → purple  

---

## **13. Analysis Tools**
- **Statistics → Protocol Hierarchy**  
- **Statistics → Conversations**  
- **Statistics → Endpoints**  
- **Statistics → IO Graphs**  
- **Analyze → Expert Information**

---

## **14. Capture Filters (BPF)**
```
host 192.168.1.10
net 192.168.1.0/24
tcp port 80
udp port 53
tcp[13] & 2 != 0      # SYN packets only
port not 22
```

---

## **15. Troubleshooting Filters**
```
tcp.analysis.retransmission
tcp.analysis.flags
tcp.analysis.duplicate_ack
tcp.len == 0
frame.contains "password"
```

---
