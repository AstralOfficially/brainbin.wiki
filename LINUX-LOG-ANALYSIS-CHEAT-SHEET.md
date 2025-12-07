### *Essential Logs, Tools, and Techniques for Security Monitoring & Incident Response*

---

## **1. Key Log Locations**
Linux logs are typically stored in:

```
/var/log/
```

### **Common Log Files**
```
/var/log/auth.log        # Authentication & sudo logs (Debian/Ubuntu)
/var/log/secure          # Authentication logs (RHEL/CentOS)
/var/log/syslog          # System-wide events
/var/log/messages        # General system messages
/var/log/kern.log        # Kernel events
/var/log/dmesg           # Boot and hardware messages
/var/log/faillog         # Failed login attempts
/var/log/btmp            # Failed login records (binary)
/var/log/wtmp            # Login history (binary)
/var/log/lastlog         # Last login info (binary)
```

---

## **2. Authentication & Access Logs**
### **View authentication events**
```
sudo cat /var/log/auth.log
sudo cat /var/log/secure
```

### **Failed login attempts**
```
sudo faillog -a
```

### **Last logged-in users**
```
last
lastb
lastlog
```

### **What to Look For**
- Repeated failed logins  
- Logins from unexpected IPs  
- Sudden privilege escalations  
- Sudo misuse  

---

## **3. System & Kernel Logs**
### **System messages**
```
sudo cat /var/log/syslog
sudo cat /var/log/messages
```

### **Kernel events**
```
sudo cat /var/log/kern.log
```

### **Boot messages**
```
dmesg
```

### **What to Look For**
- Hardware failures  
- Kernel panics  
- Driver issues  
- Unexpected reboots  

---

## **4. Service & Application Logs**
### **Systemd journal**
```
journalctl
journalctl -u <service>
journalctl -xe
journalctl --since "1 hour ago"
```

### **Service-specific logs**
```
/var/log/apache2/
/var/log/nginx/
/var/log/mysql/
/var/log/samba/
```

### **What to Look For**
- Service crashes  
- Permission errors  
- Unexpected restarts  
- Unauthorized access attempts  

---

## **5. Network & Firewall Logs**
### **UFW (Ubuntu Firewall)**
```
sudo cat /var/log/ufw.log
```

### **Firewalld (RHEL/CentOS)**
```
sudo firewall-cmd --list-all
sudo journalctl -u firewalld
```

### **IPTables Logs**
```
sudo cat /var/log/kern.log | grep -i "iptables"
```

### **What to Look For**
- Blocked inbound/outbound traffic  
- Port scanning indicators  
- Unexpected connections  

---

## **6. Log Analysis Commands**
### **Search logs**
```
grep "keyword" /var/log/syslog
grep -i "error" /var/log/auth.log
grep -R "failed" /var/log/
```

### **Filter by time**
```
journalctl --since "2024-01-01" --until "2024-01-02"
```

### **Follow logs in real time**
```
tail -f /var/log/syslog
journalctl -f
```

### **Count occurrences**
```
grep -c "Failed password" /var/log/auth.log
```

---

## **7. Binary Log Tools**
### **Failed login records**
```
lastb
```

### **Login history**
```
last
```

### **Last login per user**
```
lastlog
```

---

## **8. Common Indicators of Compromise (IOCs)**
- Multiple failed logins  
- Successful logins at unusual hours  
- New or unexpected user accounts  
- Sudo access granted unexpectedly  
- Suspicious processes in logs  
- Repeated service restarts  
- Firewall blocks from unknown IPs  
- Kernel warnings or crashes  

---

## **9. Log Analysis Workflow**
1. **Define timeframe**  
2. **Start with auth logs**  
3. **Check system & kernel logs**  
4. **Review service logs**  
5. **Analyze network/firewall logs**  
6. **Correlate events**  
7. **Extract IOCs**  
8. **Document findings**  

---
