# 🐧 Linux — Complete Guide

> **The OS underneath everything.**  
> Every container, every server, every cloud VM runs Linux.  
> You cannot be a serious ops engineer without understanding it deeply.

---

## 📖 Table of Contents

- [Why Linux? The Big Picture](#-why-linux-the-big-picture)
- [How to Think About Linux](#-how-to-think-about-linux)
- [The Foundation](#-the-foundation)
  - [The Filesystem — Where Everything Lives](#1-the-filesystem--where-everything-lives)
  - [Navigation — Moving Around](#2-navigation--moving-around)
  - [Files — Reading, Writing, Copying](#3-files--reading-writing-copying)
  - [Searching — Finding Anything Fast](#4-searching--finding-anything-fast)
  - [Permissions — Who Can Do What](#5-permissions--who-can-do-what)
  - [Users — Identities on the System](#6-users--identities-on-the-system)
  - [Processes — Running Programs](#7-processes--running-programs)
  - [Package Management — Installing Software](#8-package-management--installing-software)
  - [Beginner Project](#-beginner-project)
- [The Operator Level](#-the-operator-level)
  - [systemd — Managing Services](#1-systemd--managing-services)
  - [Networking — Understanding Traffic](#2-networking--understanding-traffic)
  - [Performance Analysis — Finding Bottlenecks](#3-performance-analysis--finding-bottlenecks)
  - [Shell Scripting — Real Automation](#4-shell-scripting--real-automation)
  - [Advanced Project](#-advanced-project)
- [The Internals Level](#-the-internals-level)
  - [Namespaces — What Containers Actually Are](#1-namespaces--what-containers-actually-are)
  - [cgroups — Resource Limits](#2-cgroups--resource-limits)
  - [eBPF — Programmable Kernel](#3-ebpf--programmable-kernel)
  - [Kernel Tuning — Production Settings](#4-kernel-tuning--production-settings)
  - [Security Hardening](#5-security-hardening)
  - [Professional Project](#-professional-project)
- [Learning Roadmap](#-learning-roadmap)
- [Common Mistakes & How to Avoid Them](#-common-mistakes--how-to-avoid-them)
- [Quick Reference Cheatsheet](#-quick-reference-cheatsheet)
- [Resources & Certification](#-resources--certification)

---

## 🌍 Why Linux? The Big Picture

Before typing a single command, understand **why this matters**.

| Fact | What it means for you |
|------|----------------------|
| 96% of the top 1 million web servers run Linux | Every site you visit is likely running on Linux |
| Every major cloud (AWS, GCP, Azure) is Linux-based | Cloud engineering = Linux engineering |
| Docker containers ARE Linux | Namespaces + cgroups = what a container actually is |
| All Kubernetes nodes run Linux | K8s internals are Linux internals |
| Linux is free and open source | You can read every line of code in the OS |

### The real reason engineers learn Linux

When production breaks at 3am, the engineers who **fix it** are the ones who understand Linux. The engineers who **wait** are the ones who don't.

Linux gives you three things nothing else does:

1. **Transparency** — You can see every process, every file, every network connection. Nothing is hidden.
2. **Control** — You can change anything: kernel settings, memory behaviour, network buffers.
3. **Automation** — Because everything is a file or a command, you can script any task completely.

---

## 🧠 How to Think About Linux

### The most important mental model

> **"In Linux, everything is a file."**

- Your hard drive? → `/dev/sda` (a file)
- Your keyboard? → `/dev/input/event0` (a file)
- Running processes? → `/proc/1234/` (a folder of files)
- Kernel settings? → `/sys/fs/cgroup/` (files you can write to)
- Network sockets? → Files
- System logs? → Files

This is why Linux is so powerful to automate. If everything is a file, everything can be read, written, and scripted with the same tools.

### The second mental model: one tree

Linux has **one single tree** starting at `/` (called "root"). There are no drive letters (no C:\ or D:\). Everything — your files, the OS, hardware devices, live kernel data — hangs off this one tree.

```
/  ← the root of everything. Think of it like the trunk of a tree.
```

### You don't need to memorise everything

You need to know **how to find things**:
- `man command` — the manual for any command
- `command --help` — quick help
- `grep` — search inside files
- Reading error messages carefully — they almost always tell you exactly what's wrong

---

## 🟢 The Foundation

---

### 1. The Filesystem — Where Everything Lives

This is the single most important thing to learn first. Know where things live and you can navigate any Linux system.

```
/                       ← root — the trunk of the whole tree
│
├── etc/                ← ALL configuration files live here
│   ├── nginx/          ← nginx web server config
│   ├── ssh/            ← SSH server config (sshd_config)
│   ├── cron.d/         ← scheduled tasks
│   └── hosts           ← hostname → IP mappings
│
├── var/                ← variable data — things that change while running
│   ├── log/            ← ALL logs: syslog, auth.log, nginx/, app logs
│   ├── lib/            ← persistent app data (databases store data here)
│   └── cache/          ← cached data that can be regenerated
│
├── home/               ← user home directories
│   ├── alice/          ← /home/alice — Alice's personal files
│   └── bob/            ← /home/bob  — Bob's personal files
│
├── root/               ← home directory for the root (admin) user
│
├── proc/               ← NOT real files! Virtual — live kernel + process info
│   ├── cpuinfo         ← CPU details (generated by kernel on demand)
│   ├── meminfo         ← memory details (live)
│   └── 1234/           ← all info about process with PID 1234
│
├── sys/                ← virtual filesystem for hardware and kernel tuning
│   └── fs/cgroup/      ← Kubernetes writes resource limits here
│
├── tmp/                ← temporary files — WIPED on every reboot
│
├── bin/                ← essential programs everyone needs: ls, cp, mv, cat
├── sbin/               ← system programs (needs root): mount, fsck, iptables
├── usr/                ← user-installed programs and libraries
│   ├── bin/            ← most programs you install land here
│   └── lib/            ← shared libraries
│
└── dev/                ← device files — hardware represented as files
    ├── sda             ← your first hard drive
    ├── sda1            ← first partition on that drive
    ├── null            ← the "trash bin" — writes disappear, reads return nothing
    ├── zero            ← infinite stream of zero bytes
    └── random          ← random data generator
```

#### The 5 directories you'll visit most as an ops engineer

| Directory | What you do there | Example command |
|-----------|------------------|-----------------|
| `/etc/` | Edit configs | `nano /etc/nginx/nginx.conf` |
| `/var/log/` | Read logs when debugging | `tail -f /var/log/syslog` |
| `/proc/` | Inspect live kernel/process state | `cat /proc/meminfo` |
| `/home/username/` | Your workspace and scripts | `cd ~` |
| `/tmp/` | Scratch space (never store permanently) | `cp bigfile.tar.gz /tmp/` |

> 💡 **Key insight about `/proc/` and `/sys/`:** These directories contain **virtual files** — they have no actual data on disk. When you read `/proc/cpuinfo`, the kernel generates the content on the spot. When you **write** to `/sys/fs/cgroup/...`, you are directly changing kernel behaviour in real time. This is how Kubernetes sets resource limits on containers.

---

### 2. Navigation — Moving Around

```bash
# WHERE AM I?
pwd
# Output: /var/log/nginx
# Tip: run this whenever you feel lost. It always tells you exactly where you are.

# WHAT'S IN THIS DIRECTORY?
ls          # basic list
ls -l       # long format — shows permissions, owner, size, date
ls -a       # show hidden files (files starting with . like .env, .bashrc)
ls -la      # both — use this one almost always
ls -lh      # human-readable file sizes (KB, MB, GB instead of bytes)

# MOVE TO A DIRECTORY
cd /var/log          # go to an absolute path (starts from /)
cd logs/             # go to a relative path (relative to where you are now)
cd ~                 # go to your home directory (same as cd /home/yourname)
cd -                 # go back to where you just were (very useful!)
cd ..                # go up one level to the parent directory
cd ../../            # go up two levels
```

**The difference between absolute and relative paths:**

```bash
# Absolute path — always starts with /
# Works from anywhere on the system
cd /etc/nginx

# Relative path — relative to where you currently are
# If you're in /etc, this takes you to /etc/nginx
cd nginx

# If you're in /home/alice, this takes you to /home/alice/nginx (might not exist!)
cd nginx
```

> 🔑 **Tab completion is your best friend.** Press Tab while typing a path and Linux will complete it. Press Tab twice to see all options. This prevents typos and saves enormous time.

---

### 3. Files — Reading, Writing, Copying

#### Reading files

```bash
# Print entire file to screen
cat /etc/hosts
# Good for small files. Bad for large files — it floods your screen.

# Page through a file (scroll with arrow keys, press q to quit)
less /var/log/syslog
# Inside less: press / to search, n for next match, G to go to end, g to go to start

# First N lines
head -n 20 /var/log/syslog      # first 20 lines
head /var/log/syslog            # default: first 10 lines

# Last N lines
tail -n 50 /var/log/syslog      # last 50 lines
tail /var/log/syslog            # default: last 10 lines

# MOST IMPORTANT: Follow a file live (new lines appear as written)
tail -f /var/log/syslog
tail -f /var/log/nginx/error.log
# This is what you use when debugging a running service in real time.
# Press Ctrl+C to stop following.

# Watch multiple files at once
tail -f /var/log/syslog /var/log/auth.log
```

#### Creating and modifying files

```bash
touch newfile.txt           # Create an empty file (or update its timestamp if it exists)
mkdir myfolder              # Create a directory
mkdir -p a/b/c/d            # Create nested directories — -p means "create parents too"

echo "hello" > file.txt     # Write to file (OVERWRITES existing content)
echo "hello" >> file.txt    # Append to file (adds to end, doesn't overwrite)
echo "hello"                # Just prints to screen (no > = no file)
```

#### Copying, moving, deleting

```bash
# COPY
cp file.txt backup.txt              # Copy file to new name in same folder
cp file.txt /tmp/                   # Copy file to /tmp/ directory
cp -r myfolder/ /tmp/myfolder/      # Copy entire directory (-r = recursive)

# MOVE / RENAME
mv file.txt newname.txt             # Rename a file
mv file.txt /tmp/                   # Move file to /tmp/
mv folder/ /opt/newfolder/          # Move and rename a directory

# DELETE
rm file.txt                         # Delete a file
rm -r folder/                       # Delete a directory and everything inside
rm -f file.txt                      # Force delete (no error if file doesn't exist)
rm -rf folder/                      # Force delete recursively — the dangerous one
```

> ⚠️ **`rm -rf` is permanent and irreversible.**
> There is no Recycle Bin. There is no Undo.
> `rm -rf /` would delete your entire operating system.
> Always double-check the path. Always. Many experienced engineers have lost data this way.
>
> **Safe habit:** Use `ls` to check what's in a folder before `rm -rf`-ing it.
> ```bash
> ls -la folder/    # check what's there first
> rm -rf folder/    # now delete
> ```

---

### 4. Searching — Finding Anything Fast

#### Search INSIDE files with `grep`

```bash
# Basic search
grep "error" /var/log/syslog
# Finds all lines containing "error"

# Case-insensitive (finds ERROR, Error, error)
grep -i "error" /var/log/syslog

# Search recursively in all files inside a directory
grep -r "database" /etc/

# Show line numbers
grep -n "fail" app.log
# Output: 42: connection fail at 2024-01-01

# Show lines AROUND a match (context)
grep -A 3 "error" app.log    # 3 lines After the match
grep -B 3 "error" app.log    # 3 lines Before the match
grep -C 3 "error" app.log    # 3 lines on each side (Context)

# Invert — show lines that DON'T match
grep -v "debug" app.log      # everything except debug lines

# Count matches
grep -c "error" app.log      # prints: 47

# Combine with pipe — search running processes
ps aux | grep nginx           # find all nginx processes
ps aux | grep -v grep         # and exclude the grep process itself
```

#### Find FILES by name or properties with `find`

```bash
# Find by name
find / -name "nginx.conf"              # find nginx.conf anywhere
find /etc -name "*.conf"               # find all .conf files in /etc
find /home -name ".env"                # find all .env files in home directories

# Suppress permission errors (you'll see a lot without this)
find / -name "*.log" 2>/dev/null

# Find by time
find /var/log -mtime -1                # modified in last 24 hours
find /tmp -mtime +7                    # older than 7 days
find /tmp -mtime +7 -delete            # find AND delete old tmp files

# Find by size
find /var/log -size +100M              # files larger than 100MB

# Find and run a command on results
find /tmp -name "*.tmp" -exec rm {} \;    # delete all .tmp files in /tmp
```

---

### 5. Permissions — Who Can Do What

This is the part most beginners find confusing. Here's how to actually understand it.

#### Reading permission strings

When you run `ls -la`, you see something like:

```
-rwxr-xr-x  1  alice  devs  4096  Apr 15 10:30  script.sh
drwxr-xr-x  2  alice  devs  4096  Apr 15 10:25  myfolder/
-rw-r--r--  1  root   root   512  Apr 15 09:00  config.txt
lrwxrwxrwx  1  root   root     7  Apr 15 08:00  lib -> usr/lib
```

Let's decode `-rwxr-xr-x`:

```
Position 1:     - = regular file
                d = directory
                l = symbolic link (shortcut)
                c = character device
                b = block device

Positions 2-4:  rwx = owner permissions
Positions 5-7:  r-x = group permissions
Positions 8-10: r-x = others permissions (everyone else)

r = read    (can see the file contents)
w = write   (can modify the file)
x = execute (can run it as a program)
- = no permission
```

So `-rwxr-xr-x` means:
- It's a **regular file**
- **Owner** can read, write, AND execute (rwx)
- **Group members** can read and execute, but NOT write (r-x)
- **Everyone else** can read and execute, but NOT write (r-x)

#### The number system (chmod numbers)

Each permission letter has a number value:

```
r = 4
w = 2
x = 1
- = 0
```

Add them up for each group:

```
rwx = 4+2+1 = 7    (full access)
rw- = 4+2+0 = 6    (read and write)
r-x = 4+0+1 = 5    (read and execute)
r-- = 4+0+0 = 4    (read only)
--- = 0+0+0 = 0    (no access)
```

So `chmod 755` means:
- Owner = 7 = rwx (full access)
- Group = 5 = r-x (read and execute)
- Others = 5 = r-x (read and execute)

#### Common permission patterns

| chmod | Pattern | When to use |
|-------|---------|-------------|
| `chmod 755` | rwxr-xr-x | Shell scripts, programs you want others to run |
| `chmod 644` | rw-r--r-- | Config files, text files, web content |
| `chmod 600` | rw------- | Private keys, passwords — only you can read |
| `chmod 700` | rwx------ | Private scripts — only you can run |
| `chmod 777` | rwxrwxrwx | ⚠️ Everyone can do everything — almost never use this |

```bash
# Change permissions
chmod 755 script.sh          # set exact permissions using numbers
chmod +x script.sh           # add execute permission for everyone
chmod -w file.txt            # remove write permission
chmod u+x,g-w file.txt       # add execute for owner, remove write for group

# Change ownership
chown alice file.txt          # change owner to alice
chown alice:devs file.txt     # change owner to alice, group to devs
chown -R alice:devs folder/   # change recursively (-R) for whole directory

# See permissions
ls -la                        # see permissions of all files in current directory
ls -la file.txt               # see permissions of one file
stat file.txt                 # detailed info including permissions in decimal
```

> 🔑 **The most common beginner mistake:** You write a bash script and try to run it with `./script.sh` but get "Permission denied". The fix is always: `chmod +x script.sh` — you need to make it executable first.

---

### 6. Users — Identities on the System

Linux is a multi-user system. Every process runs as a user. Every file is owned by a user. Understanding users is key to understanding security.

```bash
# Who am I right now?
whoami
# Output: alice

# More detail about my identity
id
# Output: uid=1001(alice) gid=1001(alice) groups=1001(alice),27(sudo),1002(devs)
# uid = user ID number
# gid = primary group ID
# groups = all groups I belong to

# Run ONE command as root (admin)
sudo apt install nginx
# sudo = "superuser do" — runs the next command as root
# You'll be asked for YOUR password (not root's password)

# Switch to another user entirely
su - alice              # switch to alice (needs alice's password or root)
su -                    # switch to root user (needs root password)
exit                    # return to your previous user

# User management (needs sudo)
adduser newuser                     # create a new user (interactive, sets password)
useradd -m -s /bin/bash newuser     # create user non-interactively
passwd alice                        # set/change alice's password
usermod -aG sudo alice              # add alice to the sudo group (-a = append, -G = group)
usermod -aG docker alice            # add alice to docker group (so she can use docker)
userdel alice                       # delete a user
userdel -r alice                    # delete user AND their home directory

# Groups
groups                  # what groups am I in?
groups alice            # what groups is alice in?
cat /etc/group          # all groups on the system
```

> 💡 **The sudo group:** If a user is in the `sudo` group (Ubuntu) or `wheel` group (RHEL), they can run `sudo` commands. This is how you give someone admin access without giving them the root password.

---

### 7. Processes — Running Programs

Every program running on your computer is a "process". Each process has a unique PID (Process ID).

```bash
# LIST processes
ps aux
# a = all users
# u = user-oriented format (shows username)
# x = include processes without a terminal
# Output columns: USER PID %CPU %MEM VSZ RSS TTY STAT START TIME COMMAND

# Find a specific process
ps aux | grep nginx
ps aux | grep python | grep -v grep    # exclude the grep itself

# LIVE process viewer
top                     # built-in, basic
htop                    # much better — install with: apt install htop
                        # in htop: F5=tree view, F9=kill, F6=sort, q=quit

# PROCESS TREE — see parent/child relationships
pstree                  # shows which processes spawned which
pstree -p               # with PIDs

# KILL processes
kill 1234               # send SIGTERM to PID 1234 (politely ask it to stop)
kill -9 1234            # send SIGKILL (force kill — cannot be ignored)
kill -15 1234           # same as kill (SIGTERM = signal 15)
pkill nginx             # kill by name (sends SIGTERM to all matching processes)
pkill -9 nginx          # force kill by name
killall nginx           # kill ALL processes named nginx

# BACKGROUND processes
command &               # run command in background immediately
Ctrl+Z                  # pause current foreground process (sends to background, stopped)
bg                      # resume the stopped process in background
fg                      # bring background process back to foreground
jobs                    # list all background jobs in this terminal session
nohup command &         # run in background AND survive if you close the terminal
                        # output goes to nohup.out unless redirected
nohup ./script.sh > /var/log/myapp.log 2>&1 &  # background + save output to log
```

#### Understanding process states (in `ps` output)

| State | Meaning |
|-------|---------|
| `R` | Running — actively using CPU |
| `S` | Sleeping — waiting for something (most processes are in this state) |
| `D` | Uninterruptible sleep — usually waiting for disk IO |
| `Z` | Zombie — process finished but parent hasn't acknowledged it yet |
| `T` | Stopped — paused (Ctrl+Z) |

---

### 8. Package Management — Installing Software

Linux uses package managers — think of them like an app store, but for the command line.

#### Ubuntu / Debian (uses `apt`)

```bash
apt update                      # ALWAYS do this first — refresh the list of available packages
apt install nginx               # install nginx
apt install nginx curl git vim  # install multiple packages at once
apt remove nginx                # remove nginx (keeps config files)
apt purge nginx                 # remove nginx AND delete its config files
apt autoremove                  # remove packages that were installed as dependencies but no longer needed
apt upgrade                     # upgrade all installed packages to latest versions
apt list --installed            # list all installed packages
apt search nginx                # search for packages related to nginx
apt show nginx                  # detailed info about a package
```

#### RHEL / Fedora / CentOS (uses `dnf` or `yum`)

```bash
dnf install nginx
dnf remove nginx
dnf update                      # upgrade all packages
dnf search nginx
dnf info nginx
dnf list installed
```

---

### 🎯 Beginner Project

Write a bash script that:
1. Checks disk usage on all partitions
2. Logs a warning if any partition is over 80% full
3. Sends an email alert (optional)
4. Runs automatically every hour via cron

```bash
#!/bin/bash
# disk-check.sh — Monitor disk usage and warn if partitions get full

THRESHOLD=80
LOG=/var/log/disk-check.log
EMAIL="admin@example.com"    # optional — set your email

# Make sure log directory exists
mkdir -p "$(dirname $LOG)"

df -H | grep -vE '^Filesystem|tmpfs|cdrom' | awk '{ print $5 " " $1 }' | while read output; do
  usage=$(echo $output | awk '{ print $1}' | cut -d'%' -f1)
  partition=$(echo $output | awk '{ print $2 }')

  if [ "$usage" -ge "$THRESHOLD" ]; then
    message="$(date '+%Y-%m-%d %H:%M:%S'): WARNING — $partition is at ${usage}% (threshold: ${THRESHOLD}%)"
    echo "$message" | tee -a "$LOG"
    # Uncomment to send email:
    # echo "$message" | mail -s "Disk Warning on $(hostname)" "$EMAIL"
  fi
done
```

To run it every hour:
```bash
chmod +x /opt/scripts/disk-check.sh   # make it executable
crontab -e                             # open cron editor
# Add this line:
0 * * * * /opt/scripts/disk-check.sh
```

---

## 🟡 The Operator Level

---

### 1. systemd — Managing Services

`systemd` is PID 1 — the **very first process** the Linux kernel starts after booting. Everything else on your system is started by systemd. It is the init system, service manager, and logging daemon all in one.

Think of systemd as the **foreman** of your entire server. It starts workers (services), watches them, restarts them if they die, and logs everything they do.

#### Essential systemctl commands

```bash
# STATUS — always check this first when something's wrong
systemctl status nginx
# Shows: is it running? last few log lines? when did it start? has it failed?

# START / STOP / RESTART
systemctl start nginx       # start the service right now
systemctl stop nginx        # stop the service right now
systemctl restart nginx     # stop then start (brief downtime)
systemctl reload nginx      # reload config WITHOUT restarting (zero downtime when supported)
systemctl kill nginx        # send signal directly to the process (use with -s)

# ENABLE / DISABLE (controls whether service starts on boot)
systemctl enable nginx      # start nginx automatically when server boots
systemctl disable nginx     # don't start nginx on boot
systemctl is-enabled nginx  # check: is it enabled?
systemctl is-active nginx   # check: is it running right now?

# DISCOVERY — what's running, what's broken
systemctl list-units                    # all active units
systemctl list-units --state=failed     # only failed units
systemctl list-units --type=service     # only services (not sockets, mounts, etc.)

# After a problem: check what broke
systemctl list-units --failed
```

#### journalctl — reading logs

```bash
# Logs for a specific service
journalctl -u nginx                         # all logs for nginx, ever
journalctl -u nginx -f                      # follow nginx logs live (like tail -f)
journalctl -u nginx --since "1 hour ago"    # logs from last hour
journalctl -u nginx --since "2024-01-01" --until "2024-01-02"

# System-wide logs
journalctl -f                   # follow ALL logs live
journalctl -p err               # only error-level and above
journalctl -p err -n 100        # last 100 error messages
journalctl -b                   # logs from this boot
journalctl -b -1                # logs from the PREVIOUS boot (useful after a crash)
journalctl --disk-usage         # how much space logs are using
journalctl --vacuum-size=500M   # shrink logs to 500MB
```

#### Writing a custom systemd service

Create `/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My Python Web App
Documentation=https://github.com/myorg/myapp
After=network.target postgresql.service    # start AFTER network and database are ready
Requires=postgresql.service                # if postgres fails, this fails too

[Service]
Type=simple                     # most common: process stays in foreground
User=myapp                      # run as this user (not root!)
Group=myapp
WorkingDirectory=/opt/myapp
EnvironmentFile=/opt/myapp/.env # load environment variables from a file
ExecStart=/opt/myapp/venv/bin/python app.py
ExecReload=/bin/kill -HUP $MAINPID  # what to do on `systemctl reload`
Restart=on-failure              # restart if the process exits with non-zero code
RestartSec=5                    # wait 5 seconds before restarting
StandardOutput=journal          # log stdout to journald
StandardError=journal           # log stderr to journald

# Resource limits (optional but recommended in production)
LimitNOFILE=65536               # max open file descriptors
MemoryMax=512M                  # max memory this service can use

[Install]
WantedBy=multi-user.target      # start in normal multi-user mode (standard)
```

```bash
systemctl daemon-reload         # REQUIRED after creating or changing a .service file
systemctl enable myapp          # enable on boot
systemctl start myapp           # start now
systemctl status myapp          # check it's running
journalctl -u myapp -f          # watch its logs
```

---

### 2. Networking — Understanding Traffic

#### IP addresses and interfaces

```bash
ip addr show                    # show all network interfaces and their IP addresses
ip addr show eth0               # show just the eth0 interface

# Output explained:
# 2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
#     link/ether 00:11:22:33:44:55  ← MAC address
#     inet 192.168.1.100/24         ← IPv4 address and subnet
#     inet6 fe80::1/64              ← IPv6 address

ip route show                   # routing table — how traffic flows to destinations
ip route get 8.8.8.8            # which route would be used to reach 8.8.8.8?
```

#### What's listening on which ports?

```bash
ss -tulnp
# t = TCP only (add u for UDP)
# u = UDP
# l = listening only (not established connections)
# n = show port numbers, not service names
# p = show the process name/PID

# Example output:
# Netid  State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
# tcp    LISTEN  0       128     0.0.0.0:80           0.0.0.0:*          nginx
# tcp    LISTEN  0       128     127.0.0.1:5432       0.0.0.0:*          postgres

# See ALL connections (not just listening)
ss -tanp
```

#### Capturing and inspecting traffic

```bash
# Capture HTTP traffic on eth0
tcpdump -i eth0 port 80

# Capture and save to file for analysis in Wireshark
tcpdump -i eth0 -w capture.pcap

# Show only traffic to/from a specific host
tcpdump -i eth0 host 192.168.1.50

# Verbose HTTP request — see exactly what's happening
curl -v https://example.com
# Shows: DNS lookup, TCP connection, TLS handshake, HTTP headers sent and received

# Check TLS certificate
openssl s_client -connect example.com:443 </dev/null 2>&1 | grep -A 5 "Certificate:"

# Test if a port is open
nc -zv example.com 443          # netcat port check
telnet example.com 80           # old school but works
```

#### Firewall

```bash
# UFW (Ubuntu — simpler)
ufw status verbose              # show current firewall rules
ufw enable                      # turn on firewall
ufw allow 22/tcp                # allow SSH
ufw allow 80/tcp                # allow HTTP
ufw allow 443/tcp               # allow HTTPS
ufw deny 3306/tcp               # block MySQL from outside
ufw allow from 10.0.0.0/24     # allow traffic from internal network only

# iptables (lower level — works everywhere)
iptables -L -n -v               # list all rules with counters
iptables -A INPUT -p tcp --dport 80 -j ACCEPT   # allow port 80
```

---

### 3. Performance Analysis — Finding Bottlenecks

When your server is slow, you need to know **why**. Is it CPU? Memory? Disk? Network?

```bash
# CPU AND MEMORY OVERVIEW (every second)
vmstat 1
# Key columns:
# r     = processes waiting for CPU (if > CPU count, you're CPU-bound)
# free  = free memory in KB
# si/so = swap in/out — if non-zero, you're swapping (very bad for performance)
# wa    = CPU time waiting for disk IO — if high, disk is the bottleneck
# us    = user CPU time  |  sy = system CPU time  |  id = idle

# DISK IO
iostat -xz 1
# Key columns:
# %util = how busy the disk is (near 100% = disk is saturated)
# await = average time per IO request in milliseconds (should be low)
# r/s, w/s = reads and writes per second

# MEMORY
free -h
# Output:
#              total    used    free    shared  buff/cache  available
# Mem:          16G     4.2G    1.1G    200M      10.7G       11G
# Swap:          2G       0B     2G
#
# IMPORTANT: "available" is what you really care about, not "free"
# Linux uses spare RAM as disk cache (buff/cache) — this is GOOD behaviour
# Only worry if "available" is very low AND swap is in use

# DISK SPACE
df -h                           # disk space per mounted filesystem
du -sh /var/log/*               # size of each directory in /var/log
du -sh /* 2>/dev/null           # find what's using space at root level
du -ah /var/log | sort -rh | head -20  # largest files in /var/log

# OPEN FILES AND NETWORK CONNECTIONS BY PROCESS
lsof -p 1234                    # all files/sockets open by process 1234
lsof -i :80                     # what process is using port 80?
lsof -u alice                   # all files open by user alice
lsof | wc -l                    # total number of open file descriptors (check for leaks)

# SYSTEM CALLS (what is this process doing?)
strace -p 1234                  # attach to running process and show all syscalls
strace -p 1234 -e trace=read,write  # only show read and write syscalls
strace -c -p 1234               # count syscalls by type (useful for profiling)

# CPU PROFILING
perf top                        # which functions are consuming the most CPU (kernel-level)
```

#### The bottleneck decision tree

```
Server is slow. Where is the problem?

Check vmstat 1:
├── r (run queue) > CPU count? → CPU bottleneck
│   → Check: which process is using CPU? (htop, ps aux --sort=-%cpu)
│   → Fix: optimize code, add more CPUs, scale horizontally
│
├── wa (wait) > 5%? → Disk IO bottleneck
│   → Check: iostat -xz 1 (which disk? what %util?)
│   → Fix: faster disk, optimize queries, add caching
│
├── si/so (swap) > 0? → Memory bottleneck (swapping!)
│   → Check: free -h (how much available memory?)
│   → Fix: add more RAM, reduce memory usage, find memory leak
│
└── All seem OK? → Network bottleneck or application problem
    → Check: ss -tanp (too many connections?)
    → Check: application logs for slow queries or timeouts
```

---

### 4. Shell Scripting — Real Automation

#### The golden rule

Every production bash script must start with:

```bash
#!/bin/bash
set -euo pipefail
```

What each flag does:
- `-e` — **exit on any error**. Without this, your script keeps running after a failure.
- `-u` — **exit on undefined variable**. Without this, a typo in a variable name (`$USRE` instead of `$USER`) silently becomes an empty string.
- `-o pipefail` — **exit if any pipe command fails**. Without this, `bad_command | grep something` succeeds even if `bad_command` fails.

This is the difference between a script that **fails safely** and one that **silently causes damage**.

#### Functions and logging

```bash
#!/bin/bash
set -euo pipefail

# Logging function — every message gets a timestamp
log() {
  echo "[$(date +'%Y-%m-%dT%H:%M:%S')] INFO  $*"
}

log_error() {
  echo "[$(date +'%Y-%m-%dT%H:%M:%S')] ERROR $*" >&2  # >&2 = write to stderr
}

# Error handling — know exactly which line and command failed
trap 'log_error "Script failed on line $LINENO. Exit code: $?"' ERR

log "Script starting..."
```

#### Variables and quoting

```bash
# ALWAYS quote variables to handle spaces and special characters
name="Alice Smith"
echo $name        # bad:  might break with spaces
echo "$name"      # good: always safe

# Default values
port="${PORT:-8080}"           # use $PORT if set, otherwise use 8080
log "${LOG_FILE:-/tmp/app.log}"

# Command substitution
current_date=$(date +%Y-%m-%d)    # capture output of a command
file_count=$(ls /tmp | wc -l)     # count files in /tmp
```

#### Arrays and loops

```bash
# Arrays
services=("nginx" "postgres" "redis" "rabbitmq")

# Loop over array
for svc in "${services[@]}"; do
  if systemctl is-active --quiet "$svc"; then
    log "$svc is running"
  else
    log_error "$svc is NOT running — attempting restart"
    systemctl restart "$svc" || log_error "Failed to restart $svc"
  fi
done

# Loop over files
for logfile in /var/log/nginx/*.log; do
  log "Processing: $logfile"
  gzip "$logfile"
done

# Loop with counter
for i in {1..5}; do
  echo "Attempt $i"
  # try something...
  sleep 1
done

# While loop
count=0
while [ $count -lt 10 ]; do
  echo "Count: $count"
  ((count++))
done
```

#### Conditionals

```bash
# File tests
if [ -f "/etc/nginx/nginx.conf" ]; then
  echo "nginx config exists"
fi

if [ ! -d "/opt/myapp" ]; then
  echo "App directory doesn't exist — creating it"
  mkdir -p /opt/myapp
fi

# Common test operators
# -f FILE    → file exists and is a regular file
# -d FILE    → file exists and is a directory
# -e FILE    → file or directory exists
# -r FILE    → file is readable
# -w FILE    → file is writable
# -x FILE    → file is executable
# -z STRING  → string is empty
# -n STRING  → string is not empty

# String comparison
if [ "$ENV" = "production" ]; then
  echo "Running in production mode"
elif [ "$ENV" = "staging" ]; then
  echo "Running in staging mode"
else
  echo "Unknown environment: $ENV"
fi

# Number comparison
if [ "$disk_usage" -ge 80 ]; then     # -ge = greater than or equal
  echo "Disk is too full!"
fi
# -eq = equal, -ne = not equal, -lt = less than, -gt = greater than
```

#### String manipulation

```bash
file="/var/log/nginx/access.log"

echo "${file##*/}"      # get filename only:     access.log
echo "${file%/*}"       # get directory only:    /var/log/nginx
echo "${file%.*}"       # remove extension:      /var/log/nginx/access
echo "${file##*.}"      # get extension only:    log
echo "${file/nginx/apache}"  # replace first:   /var/log/apache/access.log

# String length
name="hello"
echo "${#name}"         # 5

# Substring
str="Hello World"
echo "${str:6}"         # World     (from position 6)
echo "${str:0:5}"       # Hello     (from 0, length 5)
```

---

### 🎯 Advanced Project

Build a **system health dashboard script** that runs every 5 minutes and outputs a clean report:

```bash
#!/bin/bash
set -euo pipefail

# system-health.sh — Comprehensive system health check

REPORT_FILE="/var/log/health-report.txt"

{
  echo "=============================="
  echo " System Health Report"
  echo " $(hostname) — $(date)"
  echo "=============================="
  echo ""

  # CPU
  LOAD=$(cat /proc/loadavg | awk '{print $1}')
  CORES=$(nproc)
  echo "CPU"
  echo "  Load average (1min): $LOAD"
  echo "  CPU cores: $CORES"
  echo "  Interpretation: $(awk "BEGIN {if ($LOAD > $CORES) print 'OVERLOADED'; else print 'OK'}")"
  echo ""

  # Memory
  echo "Memory"
  free -h | awk '/^Mem:/ {printf "  Total: %s  Used: %s  Available: %s\n", $2, $3, $7}'
  free | awk '/^Swap:/ {if ($3 > 0) print "  WARNING: Swap in use!"}'
  echo ""

  # Disk
  echo "Disk Usage"
  df -h | grep -vE '^tmpfs|^udev|^Filesystem' | awk '{
    if ($5+0 > 85) printf "  %-20s %s CRITICAL\n", $1, $5
    else if ($5+0 > 70) printf "  %-20s %s WARNING\n", $1, $5
    else printf "  %-20s %s OK\n", $1, $5
  }'
  echo ""

  # Top 5 memory-hungry processes
  echo "Top 5 processes by memory"
  ps aux --sort=-%mem | awk 'NR>1 && NR<=6 {printf "  %-10s %s%%  %s\n", $1, $4, $11}'
  echo ""

  # Failed services
  echo "Failed Services"
  FAILED=$(systemctl list-units --state=failed --no-legend 2>/dev/null | wc -l)
  if [ "$FAILED" -gt 0 ]; then
    echo "  WARNING: $FAILED failed service(s):"
    systemctl list-units --state=failed --no-legend | awk '{print "  - " $1}'
  else
    echo "  All services OK"
  fi
  echo ""

  # Last 10 lines of syslog
  echo "Recent syslog entries"
  journalctl -n 10 --no-pager -p warning 2>/dev/null || tail -n 10 /var/log/syslog
  echo ""

} | tee "$REPORT_FILE"
```

---

## 🔴 The Internals Level

---

### The revelation that changes everything

> **Docker is not a virtual machine. A container is just a Linux process.**
>
> When you run `docker run nginx`, Linux:
> 1. Creates a normal process
> 2. Puts it in its own **PID namespace** — it can't see your other processes
> 3. Puts it in its own **network namespace** — it gets its own IP address
> 4. Mounts its own **filesystem** — it sees only the Docker image layers
> 5. Puts it in a **cgroup** — limits how much CPU and memory it can use
>
> That's it. No separate kernel. No hardware virtualisation. Just five Linux features combined cleverly.
>
> **Understanding this means you can debug ANY container problem at the OS level.**

---

### 1. Namespaces — What Containers Actually Are

A namespace is Linux's way of giving a process an **isolated view** of a system resource.

| Namespace | What it isolates | Container equivalent |
|-----------|-----------------|---------------------|
| `pid` | Process IDs | Container has its own process list |
| `net` | Network stack | Container has its own IP, ports, routing |
| `mnt` | Filesystem mounts | Container sees only its own filesystem |
| `uts` | Hostname | Container has its own hostname |
| `ipc` | Shared memory, message queues | Isolated inter-process communication |
| `user` | User and group IDs | Root inside container ≠ root on host |
| `cgroup` | cgroup hierarchy | Container sees only its own cgroups |

```bash
# See all namespaces on the system
lsns
# Output shows: NS TYPE NPROCS PID USER COMMAND
# Each container you run creates 6+ new namespaces

# See namespaces for PID 1 (systemd — the "host" init process)
ls -la /proc/1/ns/
# lrwxrwxrwx ... cgroup -> cgroup:[4026531835]
# lrwxrwxrwx ... mnt    -> mnt:[4026531840]
# lrwxrwxrwx ... net    -> net:[4026531992]
# lrwxrwxrwx ... pid    -> pid:[4026531836]
# The numbers in brackets are namespace IDs

# See namespaces for a running container
docker inspect <container_id> | grep -i pid
# Find the host PID of the main container process
ls -la /proc/<container_pid>/ns/
# Different net/pid/mnt IDs than PID 1 — these are the isolated namespaces

# Create your own PID namespace (this IS what Docker does)
unshare --pid --fork --mount-proc bash
# You now have a shell where you are PID 1!
ps aux   # only shows processes in THIS namespace
exit     # return to host namespace

# Enter a running container's namespace (like docker exec but at OS level)
nsenter --target <pid> --mount --uts --ipc --net --pid bash
```

---

### 2. cgroups — Resource Limits

cgroups (control groups) let the kernel **limit and measure** how much CPU, memory, and disk IO a process (or group of processes) can use.

When Kubernetes says a pod has `limits.memory: 512Mi`, it writes to a cgroup file. When the pod exceeds 512MB, the kernel kills it with OOMKilled.

```bash
# See which cgroup your current shell belongs to
cat /proc/$$/cgroup
# Output example:
# 0::/user.slice/user-1001.slice/session-1.scope

# Explore the cgroup hierarchy
ls /sys/fs/cgroup/
# cpu  cpuacct  cpuset  devices  freezer  memory  net_cls  net_prio  pids

# See memory limit for a cgroup (what Kubernetes sets)
cat /sys/fs/cgroup/memory/docker/<container_id>/memory.limit_in_bytes
# Output: 536870912   ← that's 512MB in bytes

# Current memory usage by a cgroup
cat /sys/fs/cgroup/memory/docker/<container_id>/memory.usage_in_bytes

# See CPU limits
cat /sys/fs/cgroup/cpu/docker/<container_id>/cpu.cfs_quota_us    # quota in microseconds
cat /sys/fs/cgroup/cpu/docker/<container_id>/cpu.cfs_period_us   # period in microseconds
# If quota/period = 0.5, the container gets 50% of one CPU core
```

#### What happens when a container hits its memory limit

```
Container uses memory
    ↓
Reaches memory.limit_in_bytes
    ↓
Kernel tries to free memory (reclaim caches)
    ↓
Still over limit?
    ↓
Kernel sends OOM (Out of Memory) kill to the container's main process
    ↓
Container exits with code 137
    ↓
In Kubernetes: pod shows OOMKilled, then restarts
```

When you see OOMKilled: either the limit is too low, or your application has a memory leak.

---

### 3. eBPF — Programmable Kernel

eBPF (Extended Berkeley Packet Filter) lets you run custom programs **inside the Linux kernel** — without modifying kernel source code, without loading kernel modules, and without rebooting.

Think of it like this: normally you can't change how the kernel works without patching and recompiling it. eBPF gives you a safe "plugin system" for the kernel.

```bash
# See what eBPF programs are currently loaded
bpftool prog list

# What can eBPF programs hook into?
# - Every system call (open, read, write, connect...)
# - Network packet processing
# - Function calls in kernel or userspace programs
# - Hardware performance counters

# bpftrace — one-liner kernel tracing
bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s opened %s\n", comm, str(args->filename)); }'
# This prints every file that any process on the system opens — in real time

# Who is making network connections right now?
bpftrace -e 'kprobe:tcp_connect { printf("%s connecting\n", comm); }'
```

#### Tools built on eBPF

| Tool | What it does |
|------|-------------|
| **Cilium** | Kubernetes networking — replaces iptables with eBPF for massive performance gains |
| **Pixie** | Zero-instrumentation profiling — see CPU, memory, network without touching your code |
| **Tetragon** | Runtime security — detect and kill malicious behaviour at the kernel level |
| **bpftrace** | One-liner tracing — like strace but for the whole system with custom logic |
| **Falco** | Runtime security monitoring and alerting |

---

### 4. Kernel Tuning — Production Settings

The Linux kernel has thousands of tunable parameters. These are the ones that matter most in production.

```bash
# See ALL kernel parameters
sysctl -a

# See current value of a parameter
sysctl net.core.somaxconn
sysctl vm.swappiness

# Change a parameter (takes effect immediately, but lost on reboot)
sysctl -w net.core.somaxconn=65535
sysctl -w vm.swappiness=10

# Make changes PERMANENT (persists across reboots)
echo "net.core.somaxconn=65535" >> /etc/sysctl.conf
echo "vm.swappiness=10" >> /etc/sysctl.conf
sysctl -p    # apply the file changes now
```

#### The most important kernel parameters for production

```bash
# NETWORKING — high-traffic web servers

# Maximum connections waiting to be accepted by the application
net.core.somaxconn = 65535           # default: 128 — way too low for prod

# TCP backlog for SYN connections (DDoS mitigation also)
net.ipv4.tcp_max_syn_backlog = 65535  # default: 1024

# Reuse TIME_WAIT sockets (speeds up connection recycling)
net.ipv4.tcp_tw_reuse = 1

# How many unacknowledged SYNs to track
net.ipv4.tcp_syncookies = 1           # helps against SYN flood attacks

# Network buffer sizes (important for high-bandwidth connections)
net.core.rmem_max = 16777216          # 16MB receive buffer
net.core.wmem_max = 16777216          # 16MB send buffer

# MEMORY

# Swap aggressiveness: 0-100 (0=never swap, 100=swap aggressively)
vm.swappiness = 10                    # default: 60 — most servers should use 10

# When to write dirty pages to disk (affects write performance vs data safety)
vm.dirty_ratio = 15                   # start writing when 15% of RAM is dirty
vm.dirty_background_ratio = 5        # background writeback at 5%

# FILE DESCRIPTORS

# Max open files system-wide
fs.file-max = 2097152                 # default: ~100000 — raise for busy servers
```

```bash
# Per-process file descriptor limits (in /etc/security/limits.conf)
# Add these lines:
*    soft    nofile    65536
*    hard    nofile    65536
root soft    nofile    65536
root hard    nofile    65536
```

---

### 5. Security Hardening

A fresh Linux server is not secure by default. These are the layers you need to add.

#### SSH hardening (edit `/etc/ssh/sshd_config`)

```bash
# CRITICAL SSH settings for production servers
Port 2222                           # change from default 22 (reduces automated scanning)
PermitRootLogin no                  # never allow direct root SSH
PasswordAuthentication no           # only allow SSH keys (not passwords)
PubkeyAuthentication yes            # allow key-based auth
AuthorizedKeysFile .ssh/authorized_keys
MaxAuthTries 3                      # lock out after 3 failed attempts
LoginGraceTime 30                   # close connection if auth takes > 30 seconds
ClientAliveInterval 300             # ping client every 5 minutes
ClientAliveCountMax 2               # disconnect after 2 missed pings
AllowUsers alice bob deploy         # whitelist specific users only
X11Forwarding no                    # disable X11 forwarding (not needed on servers)
PrintLastLog yes                    # show last login info

# After editing:
sshd -t                             # test config for syntax errors
systemctl restart sshd              # apply changes
```

#### fail2ban — automatic IP banning

```bash
# Install
apt install fail2ban

# Configure (create /etc/fail2ban/jail.local — overrides defaults)
cat > /etc/fail2ban/jail.local << 'EOF'
[DEFAULT]
bantime  = 3600        # ban for 1 hour
findtime = 600         # count failures within 10 minutes
maxretry = 5           # ban after 5 failures

[sshd]
enabled  = true
port     = 2222        # match your SSH port
logpath  = /var/log/auth.log

[nginx-http-auth]
enabled  = true
logpath  = /var/log/nginx/error.log
EOF

systemctl enable fail2ban
systemctl start fail2ban

# Check banned IPs
fail2ban-client status sshd
fail2ban-client status nginx-http-auth

# Unban an IP
fail2ban-client set sshd unbanip 1.2.3.4
```

#### AppArmor and SELinux

```bash
# AppArmor (Ubuntu/Debian)
aa-status                           # see which profiles are active
aa-enforce /etc/apparmor.d/usr.sbin.nginx   # switch nginx to enforce mode
aa-complain /etc/apparmor.d/usr.sbin.nginx  # switch to complain mode (logs but allows)

# SELinux (RHEL/CentOS/Fedora)
getenforce                          # Enforcing / Permissive / Disabled
setenforce 1                        # enable enforcing mode (temporary)
# Edit /etc/selinux/config to make permanent
sestatus                            # detailed SELinux status
audit2allow -a                      # analyse recent denials and suggest policy rules
```

#### Auditd — kernel-level audit logging

```bash
# Install
apt install auditd

# Watch a file for changes
auditctl -w /etc/passwd -p wa -k passwd_changes
# -w = watch file
# -p wa = watch for writes (w) and attribute changes (a)
# -k = key name to identify this rule in logs

# Watch a directory
auditctl -w /etc/ -p wa -k etc_changes

# Watch for a specific system call
auditctl -a always,exit -F arch=b64 -S execve -k command_execution

# Search audit logs
ausearch -k passwd_changes          # find events with key "passwd_changes"
ausearch -k passwd_changes -i       # with interpreted (human-readable) output
ausearch -ui 0                      # events by root (uid 0)

# Permanent rules (add to /etc/audit/rules.d/audit.rules)
-w /etc/passwd -p wa -k passwd_changes
-w /etc/shadow -p wa -k shadow_changes
-w /etc/sudoers -p wa -k sudoers_changes
-w /var/log/auth.log -p wa -k auth_log

# Apply
auditctl -R /etc/audit/rules.d/audit.rules
```

#### Lynis — security audit score

```bash
apt install lynis
lynis audit system
# Gives a score and specific recommendations for hardening your system
```

---

### 🎯 Professional Project

Build a production-grade server setup script:

```bash
#!/bin/bash
# server-harden.sh — Production Linux Server Setup
set -euo pipefail

log() { echo "[$(date +'%H:%M:%S')] $*"; }

log "=== Starting server hardening ==="

# 1. SSH hardening
log "Hardening SSH..."
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sed -i 's/#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/#PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/X11Forwarding yes/X11Forwarding no/' /etc/ssh/sshd_config
echo "MaxAuthTries 3" >> /etc/ssh/sshd_config
sshd -t && systemctl restart sshd
log "SSH hardened"

# 2. UFW firewall
log "Configuring firewall..."
ufw --force reset
ufw default deny incoming
ufw default allow outgoing
ufw allow 2222/tcp   # SSH on custom port
ufw allow 80/tcp     # HTTP
ufw allow 443/tcp    # HTTPS
ufw --force enable
log "Firewall configured"

# 3. fail2ban
log "Installing fail2ban..."
apt-get install -y fail2ban
systemctl enable fail2ban
systemctl start fail2ban
log "fail2ban installed"

# 4. Audit rules
log "Setting up audit rules..."
apt-get install -y auditd
cat > /etc/audit/rules.d/hardening.rules << 'RULES'
-w /etc/passwd -p wa -k passwd_changes
-w /etc/shadow -p wa -k shadow_changes
-w /etc/sudoers -p wa -k sudoers_changes
-w /etc/ssh/sshd_config -p wa -k sshd_config
RULES
systemctl restart auditd
log "Audit rules configured"

# 5. Kernel parameters
log "Tuning kernel parameters..."
cat > /etc/sysctl.d/99-hardening.conf << 'SYSCTL'
net.core.somaxconn = 65535
vm.swappiness = 10
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_tw_reuse = 1
SYSCTL
sysctl -p /etc/sysctl.d/99-hardening.conf
log "Kernel parameters applied"

# 6. Automatic security updates
log "Enabling automatic security updates..."
apt-get install -y unattended-upgrades
dpkg-reconfigure -plow unattended-upgrades
log "Automatic updates enabled"

# 7. Compliance report
log ""
log "=== COMPLIANCE REPORT ==="
log "SSH root login: $(grep '^PermitRootLogin' /etc/ssh/sshd_config)"
log "SSH password auth: $(grep '^PasswordAuthentication' /etc/ssh/sshd_config)"
log "Firewall status: $(ufw status | head -1)"
log "fail2ban: $(systemctl is-active fail2ban)"
log "auditd: $(systemctl is-active auditd)"
log "Kernel swappiness: $(sysctl -n vm.swappiness)"
log "==========================="
log "Hardening complete!"
```

---

## 📅 Learning Roadmap

```
WEEK 1–2   🟢 BEGINNER
           ├── Filesystem tree — know where everything lives
           ├── Navigation: pwd, ls, cd
           ├── File operations: cat, less, tail -f, cp, mv, rm
           └── Searching: grep, find

WEEK 2–3   🟢 BEGINNER
           ├── Permissions: chmod, chown, rwx and number system
           ├── Users: whoami, sudo, adduser, usermod
           ├── Processes: ps, htop, kill, nohup
           └── Packages: apt/dnf install/remove/update

WEEK 4–5   🟡 ADVANCED
           ├── systemd: systemctl start/stop/enable, journalctl
           ├── Writing custom .service files
           └── Beginner project: disk check script + cron

WEEK 5–6   🟡 ADVANCED
           ├── Networking: ip, ss, tcpdump, curl -v, ufw
           └── Performance: vmstat, iostat, free, lsof, strace

WEEK 7–8   🟡 ADVANCED
           ├── Bash scripting: set -euo pipefail, functions, trap
           ├── Arrays, loops, conditionals, string manipulation
           └── Advanced project: health dashboard script

WEEK 9–10  🔴 Professional
           ├── Namespaces: what containers actually are
           ├── cgroups: resource limits, OOMKilled
           └── eBPF: bpftrace one-liners, Cilium/Pixie overview

WEEK 11–12 🔴 Professional
           ├── Kernel tuning: sysctl, /proc, /sys
           ├── Security: SSH hardening, fail2ban, AppArmor/SELinux, auditd
           └── Professional project: full server hardening script
```

---

## ❌ Common Mistakes & How to Avoid Them

| Mistake | What goes wrong | How to avoid |
|---------|----------------|--------------|
| `rm -rf /wrong/path` | Permanent data loss | Always `ls` the path first. Use `rm -i` for interactive confirmation. |
| Forgetting `chmod +x` | "Permission denied" when running scripts | Always `chmod +x script.sh` after creating a bash script. |
| Editing live config without backup | Can't undo a bad change | Always `cp file.conf file.conf.bak` before editing. |
| Not running `systemctl daemon-reload` | New service file is ignored | Always reload after creating or editing `.service` files. |
| `systemctl start` without `enable` | Service disappears after reboot | Always `enable` services you want to persist. |
| Not quoting variables in scripts | Breaks on filenames with spaces | Always `"$variable"` with quotes. |
| Not using `set -euo pipefail` | Scripts silently continue after failure | First line of every script, always. |
| Running everything as root | Security risk, easy to make mistakes | Use a normal user + `sudo` only when needed. |
| Writing to `/tmp` and expecting it to persist | Data gone after reboot | Use `/var/lib/` or `/opt/` for persistent data. |
| Changing kernel params without testing | Can break networking or crash system | Test with `sysctl -w` first (temporary), add to conf after confirming. |

---

## ⚡ Quick Reference Cheatsheet

```bash
### NAVIGATION
pwd                          # where am I?
ls -la                       # what's here? (all files + permissions)
cd /path                     # go to absolute path
cd -                         # go back to previous directory
cd ..                        # go up one level

### READING FILES
cat file.txt                 # print file
less file.txt                # page through file (q to quit)
tail -f /var/log/syslog      # watch live (Ctrl+C to stop)
head -n 20 file.txt          # first 20 lines

### FILES
touch file.txt               # create empty file
cp file dest                 # copy
mv file newname              # move/rename
rm -rf folder/               # delete (permanent!)
mkdir -p a/b/c               # create nested dirs

### SEARCH
grep -rni "text" /path/      # search in files (recursive, case-insensitive, line numbers)
find / -name "file.txt" 2>/dev/null   # find by name
ps aux | grep nginx          # find running process

### PERMISSIONS
chmod +x script.sh           # make executable
chmod 755 script.sh          # rwxr-xr-x
chmod 644 file.txt           # rw-r--r--
chown user:group file        # change owner

### USERS
whoami && id                 # who am I?
sudo command                 # run as root
usermod -aG sudo alice       # give alice sudo access

### PROCESSES
ps aux                       # all processes
htop                         # live dashboard
kill -9 PID                  # force kill
pkill nginx                  # kill by name
nohup cmd &                  # background + survives logout

### PACKAGES
apt update && apt install pkg   # Ubuntu/Debian
dnf install pkg                 # RHEL/Fedora

### SYSTEMD
systemctl status nginx          # is it running?
systemctl start|stop|restart nginx
systemctl enable nginx          # start on boot
journalctl -u nginx -f          # live logs
journalctl -p err -n 50         # last 50 errors

### NETWORKING
ip addr show                    # my IP addresses
ss -tulnp                       # listening ports + process names
tcpdump -i eth0 port 80         # capture traffic
curl -v https://example.com     # verbose HTTP request
ufw allow 443/tcp               # open a port

### PERFORMANCE
vmstat 1                        # CPU/memory/IO per second
iostat -xz 1                    # disk IO stats
free -h                         # memory
df -h                           # disk space
lsof -i :80                     # what's on port 80?
strace -p PID                   # what syscalls is this process making?

### INTERNALS
lsns                            # all namespaces (containers!)
cat /proc/$$/cgroup             # my cgroup
sysctl vm.swappiness            # kernel parameter
sysctl -w vm.swappiness=10      # change it
```

---

## 📚 Resources & Certification

### Free learning resources

| Resource | Type | Level | Link |
|----------|------|-------|------|
| The Linux Command Line | Free book (full PDF) | Beginner | [linuxcommand.org](https://linuxcommand.org/tlcl.php) |
| OverTheWire: Bandit | Gamified — learn by hacking | Beginner | [overthewire.org/wargames/bandit](https://overthewire.org/wargames/bandit/) |
| Linux Journey | Interactive web lessons | Beginner | [linuxjourney.com](https://linuxjourney.com) |
| Julia Evans' zines | Beautiful visual explanations | Beginner–Advanced | [wizardzines.com](https://wizardzines.com) |
| Brendan Gregg — Linux Performance | The definitive reference | Advanced | [brendangregg.com/linuxperf.html](https://www.brendangregg.com/linuxperf.html) |
| Linux Kernel Labs | Deep kernel internals | Professional | [linux-kernel-labs.github.io](https://linux-kernel-labs.github.io) |
| eBPF.io | eBPF ecosystem guide | Professional | [ebpf.io](https://ebpf.io) |

### Certification

**LFCS — Linux Foundation Certified Sysadmin**
- Format: hands-on performance-based exam (not multiple choice)
- Duration: 2 hours
- Topics: essential commands, users, networking, services, storage, security
- Prep: [killer.sh LFCS simulator](https://killer.sh) (highly recommended)
- Recommended: complete through the Advanced phase of this roadmap first

---

*Built for DevOps engineers*

*Linux is not something you learn once and forget. It is a system you understand more deeply every year you work with it. Every production incident teaches you something the documentation doesn't.*

