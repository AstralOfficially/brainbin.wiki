### *Essential Commands for Linux Navigation, Scripting, and Cybersecurity Work*

---

## **1. File & Directory Navigation**
```
pwd                     # Print working directory
ls                      # List files
ls -l                   # Long listing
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
tac file.txt            # Reverse view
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
curl <url>              # Fetch URL
wget <url>              # Download file
```

---

## **8. Process Management**
```
ps aux                  # List processes
kill <PID>              # Kill process
kill -9 <PID>           # Force kill
jobs                    # List background jobs
bg                      # Resume job in background
fg                      # Bring job to foreground
```

---

## **9. Archives & Compression**
```
tar -cvf file.tar dir       # Create tar
tar -xvf file.tar           # Extract tar
tar -czvf file.tar.gz dir   # Create gzip
tar -xzvf file.tar.gz       # Extract gzip
zip file.zip file           # Zip file
unzip file.zip              # Unzip file
```

---

## **10. Variables & Environment**
```
echo $VAR               # Print variable
export VAR=value        # Set environment variable
env                     # Show environment
set                     # Show shell variables
```

---

## **11. Bash Scripting Basics**
```
#!/bin/bash             # Script header
echo "Hello"            # Print text
read var                # Read input
if [ condition ]; then  # If statement
for i in {1..5}; do     # Loop
function name() { }     # Function
```

---

## **12. Useful Shortcuts**
```
Ctrl + C                # Stop process
Ctrl + Z                # Suspend process
Ctrl + D                # Logout / end input
!!                      # Repeat last command
history                 # Show command history
!n                      # Run command #n
```

