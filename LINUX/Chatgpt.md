Here is a practical list of **Linux Management Commands** that every DevOps Engineer should know. These commands help you manage servers, users, processes, storage, networking, services and security.

# **1. System management commands**

| Command       | Purpose                      |
| ------------- | ---------------------------- |
| `uname -a`    | System information           |
| `hostnamectl` | Hostname and OS details      |
| `uptime`      | Server uptime and load       |
| `whoami`      | Current username             |
| `who`         | Logged-in users              |
| `date`        | Current date and time        |
| `timedatectl` | Timezone and time settings   |
| `history`     | Previously executed commands |
| `clear`       | Clear terminal               |

# **2. CPU and memory management**

| Command    | Purpose                        |
| ---------- | ------------------------------ |
| `top`      | Live process monitoring        |
| `htop`     | Interactive process monitoring |
| `free -h`  | RAM usage                      |
| `lscpu`    | CPU information                |
| `vmstat 1` | System resource statistics     |
| `mpstat`   | CPU usage                      |
| `ps aux`   | Running processes              |
| `uptime`   | Load average                   |

Examples:

```
free -h
top
ps aux --sort=-%mem | head
ps aux --sort=-%cpu | head
```

# **3. Disk and storage management**

| Command        | Purpose                    |
| -------------- | -------------------------- |
| `lsblk`        | List disks and partitions  |
| `df -h`        | Filesystem usage           |
| `du -sh /path` | Directory size             |
| `fdisk -l`     | Disk partition information |
| `blkid`        | Filesystem UUID            |
| `mount`        | Mount filesystems          |
| `umount`       | Unmount filesystems        |
| `findmnt`      | Show mounted filesystems   |
| `pvs`          | LVM physical volumes       |
| `vgs`          | LVM volume groups          |
| `lvs`          | LVM logical volumes        |

Examples:

```
df -hT
lsblk
sudo du -sh /var/log
sudo pvs
sudo vgs
sudo lvs
```

# **4. User and permission management**

| Command    | Purpose                          |
| ---------- | -------------------------------- |
| `useradd`  | Create user                      |
| `adduser`  | Create user interactively        |
| `usermod`  | Modify user                      |
| `userdel`  | Delete user                      |
| `passwd`   | Change password                  |
| `groupadd` | Create group                     |
| `groups`   | Show user groups                 |
| `id`       | User ID and group information    |
| `chmod`    | Change file permissions          |
| `chown`    | Change file ownership            |
| `sudo`     | Execute with elevated privileges |

Examples:

```
sudo adduser devops
sudo usermod -aG sudo devops
id devops
sudo passwd devops
```

# **5. Service management using systemd**

These are particularly important in production environments.

| Command                               | Purpose              |
| ------------------------------------- | -------------------- |
| `systemctl start nginx`               | Start service        |
| `systemctl stop nginx`                | Stop service         |
| `systemctl restart nginx`             | Restart service      |
| `systemctl reload nginx`              | Reload configuration |
| `systemctl status nginx`              | Check service status |
| `systemctl enable nginx`              | Enable at boot       |
| `systemctl disable nginx`             | Disable at boot      |
| `systemctl list-units --type=service` | List services        |

Example:

```
sudo systemctl status docker
sudo systemctl restart docker
sudo systemctl enable docker
```

# **6. Process management**

| Command       | Purpose                           |
| ------------- | --------------------------------- |
| `ps aux`      | List processes                    |
| `pgrep nginx` | Find process ID                   |
| `kill PID`    | Terminate process                 |
| `kill -9 PID` | Force terminate                   |
| `pkill nginx` | Kill by process name              |
| `nohup`       | Keep process running after logout |
| `jobs`        | List shell jobs                   |
| `bg`          | Run job in background             |
| `fg`          | Bring job to foreground           |

Example:

```
ps aux | grep nginx
pgrep -a nginx
sudo kill PID
```

# **7. Network management**

| Command       | Purpose              |
| ------------- | -------------------- |
| `ip addr`     | Show IP addresses    |
| `ip route`    | Show routing table   |
| `ping`        | Test connectivity    |
| `ss -tulpn`   | Show listening ports |
| `netstat`     | Network statistics   |
| `curl`        | Test HTTP APIs       |
| `wget`        | Download files       |
| `traceroute`  | Trace network route  |
| `dig`         | DNS lookup           |
| `nslookup`    | DNS lookup           |
| `hostname -I` | Show server IP       |

Examples:

```
ip addr
ip route
sudo ss -tulpn
curl -I https://google.com
dig google.com
```

# **8. Package management (Ubuntu)**

```
sudo apt update
sudo apt upgrade -y
sudo apt install nginx -y
sudo apt remove nginx
sudo apt autoremove -y
apt list --installed
```

# **9. Log management**

| Command               | Purpose          |
| --------------------- | ---------------- |
| `journalctl`          | System logs      |
| `journalctl -u nginx` | Nginx logs       |
| `journalctl -f`       | Follow live logs |
| `dmesg`               | Kernel messages  |
| `tail -f file.log`    | Follow log file  |
| `grep ERROR file.log` | Search errors    |
| `logrotate`           | Rotate logs      |

Examples:

```
sudo journalctl -u docker -f
sudo journalctl -p err -b
sudo tail -f /var/log/syslog
```

# **10. Backup and file management**

```
cp file.txt backup.txt
mv old.txt new.txt
rm file.txt
mkdir backup
tar -czvf backup.tar.gz /data
tar -xzvf backup.tar.gz
rsync -avz /source/ /destination/
scp file.txt user@server:/tmp/
```

# **11. Important DevOps troubleshooting commands**

These are especially useful when managing production servers.

| Situation              | Command                        |
| ---------------------- | ------------------------------ |
| Server running slowly  | `top`                          |
| RAM exhausted          | `free -h`                      |
| Disk full              | `df -h`                        |
| Find large directories | `du -sh /* 2>/dev/null`        |
| Port already occupied  | `sudo ss -tulpn`               |
| Service not starting   | `journalctl -u SERVICE -n 100` |
| Check network          | `ping`                         |
| Check DNS              | `dig`                          |
| Check process          | `ps aux`                       |
| Check open files       | `lsof`                         |
| Check kernel errors    | `dmesg -T`                     |

# **12. Practice these commands**

**Linux practical checklist**

0/8 completed

Check CPU and RAM usage

Find which directory consumes the most disk space

Find which process is using port 9000

Check whether Docker is running

Find the last 100 lines of system logs

Create a new Linux user named devops

Check disk partitions and LVM configuration

Find the top 5 CPU-consuming processes

**My recommendation:** Master these five areas first: systemd, storage/LVM, networking, process management and logs. They are essential for real-world Linux server administration and DevOps interviews.
