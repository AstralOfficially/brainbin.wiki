### *Essential Commands for Cybersecurity, System Navigation, and Analysis*

---

## **1. File & Directory Navigation**
```
pwd                     # Show current directory
ls                      # List files
ls -l                   # Long format
ls -a                   # Show hidden files
cd <dir>                # Change directory
cd ..                   # Up one level
cd /                    # Root directory
cd ~                    # Home directory
```

---

## **2. File & Directory Management**
```
touch file.txt          # Create empty file
mkdir newdir            # Create directory
mkdir -p a/b/c          # Create nested directories
cp file1 file2          # Copy file
cp -r dir1 dir2         # Copy directory
mv old new              # Move/rename
rm file.txt             # Remove file
rm -r dir               # Remove directory
rm -rf dir              # Force remove (dangerous)
```

---

## **3. Viewing & Editing Files**
```
cat file.txt            # View file
tac file.txt            # View reversed
less file.txt           # Scrollable view
head file.txt           # First 10 lines
tail file.txt           # Last 10 lines
tail -f file.txt        # Live updates
nano file.txt           # Edit file
vim file.txt            # Edit file (advanced)
```

---

## **4. Searching & Filtering**
```
grep "text" file        # Search text
grep -i "text" file     # Case-insensitive
grep -r "text" dir      # Recursive search
find /path -name file   # Find file by name
wc -l file              # Count lines
sort file               # Sort lines
uniq file               # Remove duplicates
```

---

## **5. Permissions & Ownership**
```
chmod 755 file          # Change permissions
chmod u+x script.sh     # Add execute for user
chown user file         # Change owner
chown user:group file   # Change owner & group
ls -l                   # View permissions
```

---

## **6. System Information**
```
uname -a                # System info
hostname                # Hostname
uptime                  # System uptime
df -h                   # Disk usage
du -sh *                # Directory sizes
free -h                 # Memory usage
top                     # Running processes
htop                    # Enhanced process viewer
```

---

## **7. Networking Commands**
```
ip a                    # Show IP addresses
ip r                    # Show routes
ping <host>             # Test connectivity
traceroute <host>       # Trace path
ss -tulnp               # Show open ports
netstat -tulnp          # (Older systems)
curl <url>              # Fetch URL
wget <url>              # Download file
```

---

## **8. Package Management**
### **Debian/Ubuntu**
```
apt update              # Refresh packages
apt upgrade             # Upgrade packages
apt install <pkg>       # Install package
apt remove <pkg>        # Remove package
```

### **RHEL/CentOS/Fedora**
```
yum install <pkg>
dnf install <pkg>
rpm -qa                 # List installed packages
```

---

## **9. Process & Service Management**
```
ps aux                  # List processes
kill <PID>              # Kill process
kill -9 <PID>           # Force kill
systemctl status svc    # Service status
systemctl start svc     # Start service
systemctl stop svc      # Stop service
systemctl enable svc    # Enable at boot
```

---

## **10. Archives & Compression**
```
tar -cvf file.tar dir   # Create tar
tar -xvf file.tar       # Extract tar
tar -czvf file.tar.gz dir   # Create gzip
tar -xzvf file.tar.gz       # Extract gzip
zip file.zip file        # Zip file
unzip file.zip           # Unzip file
```

---

## **11. User & Group Management**
```
adduser user            # Add user
passwd user             # Set password
deluser user            # Delete user
groupadd group          # Add group
usermod -aG group user  # Add user to group
```

---

## **12. Useful Shortcuts**
```
Ctrl + C                # Stop process
Ctrl + Z                # Suspend process
Ctrl + D                # Logout / end input
!!                      # Repeat last command
history                 # Show command history
```

---
