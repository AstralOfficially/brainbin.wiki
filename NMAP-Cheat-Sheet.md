### *Network Mapper — Essential Commands for Security & Reconnaissance*

---
**Linux Code: Installing NMAP**
```
sudo apt install nmap
```

---
**Linux Code: for NMAP Manual**
```
man nmap
```

**or Nmap documentation available online at nmap.org/docs.html**

---

## **Check for Live System**
**1. Something as simple as ping can provide this. This gives you a list of what's actually alive on your network subnet.**

* Normally, if we would like to know if a host is up, we need to ping a specific IP address, but since we would like to ping an entire network
* For example, home network 10.7.1.0/24 has 254 possible hosts
* Use nmap to ping all possible hosts using

```
nmap -sP 10.7.1.0/24
```

**Default scan**  
**Host discovery only**  
**Skip ping; treat host as up**

```
nmap <target>                     
nmap -sn <target>                 
nmap -Pn <target>                 
```

---

## **Port Scanning**
**2. Check for Open Ports. Once you know which IP addresses are active, find what ports they're listening on**
**For example, I wanna hack websites in particular, so that I will be looking for ports 80/443; these ports are typically open when they are running a website**

**Linux Code: with specific network 10.7.1.0/24**
```
sudo nmap -sT -p 80,443 10.7.1.0/24
```

* STATE: CLOSED - NOT AVAILABLE
* STATE: OPEN - Maybe it's the web server
* -sT (TCP Connect [Full open scan])
* TCP uses a 3-way handshake(SYN->SYN-ACK->ACK)
* IDS(Intrusion Detection System) on Firewalls might catch on to this

**Stealthy Linux Code: with specific network 10.7.1.0/24**

```
sudo nmap -sS -p 80,443 10.7.1.0/24
```

* -sS (TCP Connect [Half open scan])
* TCP uses a 3-way handshake(SYN->SYN-ACK->Drop and not continuing)

**In this example, I am going to specify the port; otherwise, it will scan the first 1000 common ports**
**We will run Wireshark concurrently with the nmap code to see the TCP handshake filtered by the specific IP that I used.**

**Linux Code:**
```
sudo nmap -sT 10.7.1.226
```
* last result for -sT [RST, ACK] ending a conversation on a TCP

**Linux Code:**
```
sudo nmap -sS 10.7.1.226
```
* last result for -sS [RST] ending a conversation on a TCP


**Specific port**  
**Port range**  
**All 65535 ports**  
**Fast scan (top 100 ports)**

```
nmap -p 80 <target>               
nmap -p 1-1000 <target>           
nmap -p- <target>                 
nmap -F <target>                  
```

---

## **Scan Types**
**3. Scan beyond IDS. Sometimes your scanning efforts need to be altered to avoid those pesky intrusion detection systems**
```
nmap -sS <target>                 
nmap -sT <target>                 
nmap -sU <target>                 
nmap -sA <target>                 
nmap -sN <target>                 
nmap -sF <target>                 
nmap -sX <target>                 
```
**SYN (half‑open)**  
**TCP connect**  
**UDP scan**  
**ACK scan (firewall mapping)**  
**Null scan**  
**FIN scan**  
**Xmas scan**


**Linux code: using -D for decoy IP 10.7.1.80**
```
nmap -sS -D 10.7.1.80 10.7.1.226
```
* So it's nmap , stealthy, -D decoy IP 10.7.1.80 , target IP 10.7.1.226. 
* In this case, I am changing the source IP to cover my tracks

**We can do this as well by using NSE(NMAP Scripting Engine)**
* https://nmap.org/nsedoc/categories/vuln.html or use a code

**Linux code: Using all scripts in that category**
```
sudo nmap --script vuln 10.7.1.226
```

---

## **Service & Version Detection**
**4. Perform banner grabbing. Banner grabbing and OS fingerprinting will tell you what operating system is on the machines and which services they are running**
```
nmap -sV <target>                 
nmap -sV --version-intensity 9    
```
**Service/version detection**  
**Aggressive version detection**

---

## **OS Detection**
**5. Scan for vulnerabilities. Perform a more focused look at the vulnerabilities these machines haven't been patched for yet**
```
nmap -O <target>                  
nmap -A <target>                  
```
**OS fingerprinting**  
**OS + version + scripts + traceroute**

---

## **Nmap Scripting Engine (NSE)**
**6. Draw Network Diagrams. A good network will display all the logical and physical pathways to targets you might like**
```
nmap --script <script> <target>   
nmap --script vuln <target>       
nmap --script safe <target>       
nmap --script discovery <target>  
```
**Run script**  
**Vulnerability scripts**  
**Safe scripts**  
**Discovery scripts**

---

## **Timing Templates**
**7. Prepare Proxies. This obscures your efforts to keep you hidden.**
```
nmap -T0 <target>                 
nmap -T1 <target>                 
nmap -T2 <target>                 
nmap -T3 <target>                 
nmap -T4 <target>                 
nmap -T5 <target>                 
```
**Paranoid**  
**Sneaky**  
**Polite**  
**Normal**  
**Aggressive (fast)**  
**Insane (very fast)**

---

## **8. Output Options**
```
nmap -oN scan.txt <target>        
nmap -oG scan.gnmap <target>      
nmap -oX scan.xml <target>        
nmap -oA scan <target>            
```
**Normal output**  
**Grepable output**  
**XML output**  
**All formats**

---

## **9. Host Discovery**
```
nmap -sn 192.168.1.0/24           
nmap -PR <target>                 
nmap -PS <target>                 
nmap -PE <target>                 
```
**Ping sweep**  
**ARP scan**  
**SYN ping**  
**ICMP echo ping**

---

## **10. Firewall / IDS Evasion**
```
nmap -f <target>                  
nmap --mtu 32 <target>            
nmap -D RND:10 <target>           
nmap -S <spoofed-IP> <target>     
nmap --data-length 50 <target>    
```
**Fragment packets**  
**Custom packet size**  
**Decoy scan**  
**Spoof source IP**  
**Random payload**

---

## **11. Useful Combined Examples**
```
nmap -sS -sV -O -p- -T4 <target>  
nmap -A -T4 <target>              
nmap -sU -sS -p U:53,T:1-1000 <target>  
nmap --script vuln -sV <target>   
```
**Full recon**  
**Fast detailed scan**  
**Mixed UDP/TCP**  
**Vulnerability scan**

---
