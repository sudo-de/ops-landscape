# 🌐 Networking — Complete Guide

> **How data moves between machines.**  
> DNS, TCP, HTTP, firewalls, load balancers, TLS, service mesh.  
> You cannot debug production without understanding networking.

---

## 📖 Table of Contents

- [Why Networking Matters](#-why-networking-matters)
- [How to Think About Networking](#-how-to-think-about-networking)
- [The Foundation](#-the-foundation)
  - [The Mental Model — What Actually Happens](#1-the-mental-model--what-actually-happens)
  - [IP Addresses & Ports](#2-ip-addresses--ports)
  - [DNS — The Internet's Phone Book](#3-dns--the-internets-phone-book)
  - [HTTP — How the Web Talks](#4-http--how-the-web-talks)
  - [Essential Tools](#5-essential-tools)
  - [Project](#Fn-project)
- [The Operator Level](#-the-operator-level)
  - [TCP Deep Dive](#1-tcp-deep-dive)
  - [Firewalls — Controlling Traffic](#2-firewalls--controlling-traffic)
  - [TLS / HTTPS — Encrypted Communication](#3-tls--https--encrypted-communication)
  - [Load Balancing](#4-load-balancing)
  - [Debugging](#5-debugging)
  - [Project](#Op-project)
- [The Internals Level](#-the-internals-level)
  - [Service Mesh & mTLS](#1-service-mesh--mtls)
  - [VPC Design & Multi-Region](#2-vpc-design--multi-region)
  - [BGP & Routing Internals](#3-bgp--routing-internals)
  - [Kernel Networking Tuning](#4-kernel-networking-tuning)
  - [Project](#In-project)
- [Common Mistakes & How to Avoid Them](#-common-mistakes--how-to-avoid-them)
- [Debugging Playbook — When Things Break](#-debugging-playbook--when-things-break)
- [Quick Reference Cheatsheet](#-quick-reference-cheatsheet)
- [Resources](#-resources)

---

## 🌍 Why Networking Matters

| Scenario | What you need to know |
|----------|----------------------|
| Your app can't reach the database | Ports, firewalls, DNS resolution |
| Users are getting 502 Bad Gateway | Load balancer, upstream health, TLS |
| Site is slow for users in India | CDN, latency, routing, DNS TTL |
| Kubernetes pod can't reach another pod | CNI, network policies, service mesh |
| SSH is being brute-forced | Firewalls, fail2ban, port blocking |

> **The truth:** Every production incident involves networking at some level. Even "app bugs" often turn out to be timeouts, DNS failures, or firewall rules. Networking knowledge is what lets you rule out the infrastructure and find the real problem.

---

## 🧠 How to Think About Networking

### The layers model (simplified)

Think of networking like sending a letter through a postal system. Each layer adds its own envelope:

```
Layer 7 — Application   Your actual data (HTTP, DNS, SSH, SMTP)
                        "Dear Server, please give me /index.html"
           ↓ wrapped in ↓
Layer 4 — Transport     Reliability & ports (TCP or UDP)
                        "Deliver this to port 80, guarantee it arrives"
           ↓ wrapped in ↓
Layer 3 — Network       Routing across machines (IP)
                        "Send this to IP address 93.184.216.34"
           ↓ wrapped in ↓
Layer 2 — Link          Local delivery (Ethernet, WiFi)
                        "Hand this to the machine with MAC 00:11:22:33:44:55"
```

When debugging, **work from the bottom up**:
1. Can machines reach each other at all? (Layer 3 — `ping`)
2. Can they connect on the right port? (Layer 4 — `nc`, `telnet`)
3. Is the application responding? (Layer 7 — `curl`)

### Everything is packets

All data on a network is broken into small chunks called **packets**. A 10MB file becomes thousands of packets, each travelling independently across the internet and reassembled at the destination. This is why you can stream video even with some packet loss — the protocol handles gaps.

---

## 🟢 The Foundation

---

### 1. The Mental Model — What Actually Happens

When you type `https://google.com` in your browser, here is **exactly** what happens:

```
Step 1: DNS Resolution — "What is google.com's IP address?"
─────────────────────────────────────────────────────────
Browser → Check local cache (have I looked this up recently?)
        → Check /etc/hosts (is it hardcoded locally?)
        → Ask DNS resolver (usually your router: 192.168.1.1)
        → Resolver asks Root DNS servers → .com nameservers → google.com nameservers
        → Answer: 142.250.80.46
        → Cache the answer for the TTL duration (e.g. 300 seconds)

Step 2: TCP Connection — "Open a communication channel"
─────────────────────────────────────────────────────────
Browser → SYN ──────────────────────────────► Google server
Browser ◄────────────────────────── SYN-ACK ← Google server
Browser → ACK ──────────────────────────────► Google server
[Connection established — takes ~1 round trip]

Step 3: TLS Handshake — "Prove who you are and encrypt everything"
─────────────────────────────────────────────────────────
Browser → ClientHello (supported TLS versions, cipher suites)
Google  → ServerHello + Certificate (here's my identity proof)
Browser → Verify certificate (is this really Google? check CA signature)
Both    → Exchange keys, agree on encryption
[All future data is now encrypted — takes ~1-2 round trips]

Step 4: HTTP Request — "Ask for the page"
─────────────────────────────────────────────────────────
Browser → GET / HTTP/1.1
          Host: google.com
          Accept: text/html
          ...

Google  → HTTP/1.1 200 OK
          Content-Type: text/html
          ...
          <html>...</html>

Step 5: Render the page, load sub-resources (CSS, JS, images)
─────────────────────────────────────────────────────────
Each sub-resource may need new DNS lookups, new TCP connections, new HTTP requests.
```

> 💡 **The key insight:** What feels like "loading a page" is actually 5+ distinct protocols working together, each with their own failure modes. When something breaks, one of these steps failed. Knowing which one tells you where to look.

---

### 2. IP Addresses & Ports

#### IP Addresses — the address of a machine

```
IPv4: 192.168.1.100
      4 numbers, each 0-255, separated by dots
      ~4 billion possible addresses (running out!)

IPv6: 2001:0db8:85a3:0000:0000:8a2e:0370:7334
      8 groups of 4 hex digits
      ~340 undecillion possible addresses (basically unlimited)
```

#### Special IP ranges you must know

| Range | What it is | Example |
|-------|-----------|---------|
| `127.0.0.0/8` | Loopback — your own machine | `127.0.0.1` = localhost |
| `10.0.0.0/8` | Private network | Internal servers |
| `172.16.0.0/12` | Private network | Docker default |
| `192.168.0.0/16` | Private network | Home/office WiFi |
| `0.0.0.0` | "All interfaces" — listen on everything | Used in server configs |

> When you see `0.0.0.0:80` in `ss -tulnp` output, it means the service is listening on **port 80 on ALL network interfaces** — accessible from outside.  
> When you see `127.0.0.1:5432`, it means postgres is listening on **localhost only** — not accessible from outside. This is correct for databases.

#### Ports — the "door" into a service on a machine

A machine has one IP address but can run many services. Ports (1–65535) are like numbered doors — each service listens on a specific door.

| Port | Protocol | Service |
|------|----------|---------|
| 22 | TCP | SSH |
| 25 | TCP | SMTP (email sending) |
| 53 | TCP/UDP | DNS |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 8080 | TCP | Common dev/app port |
| 27017 | TCP | MongoDB |

#### Subnets and CIDR notation

```
192.168.1.0/24
             ↑
             24 = the first 24 bits are the "network" part
                  the remaining 8 bits are for hosts
                  → 2^8 = 256 addresses (192.168.1.0 to 192.168.1.255)

10.0.0.0/8   → 2^24 = 16 million addresses
10.0.0.0/16  → 2^16 = 65,536 addresses
10.0.0.0/24  → 2^8  = 256 addresses
10.0.0.0/32  → 1 specific address only
```

---

### 3. DNS — The Internet's Phone Book

DNS (Domain Name System) converts human-readable names (`google.com`) into IP addresses (`142.250.80.46`).

#### How DNS resolution works (step by step)

```
You type: google.com

1. Browser cache          → "Did I look this up in the last few minutes?"
2. OS cache               → "Is it in /etc/hosts or the OS DNS cache?"
3. Recursive resolver     → Usually your ISP or 8.8.8.8 (Google) or 1.1.1.1 (Cloudflare)
4. Root nameservers       → 13 sets of servers worldwide. Know who handles .com
5. TLD nameservers        → Handle .com, .org, .net etc. Know who handles google.com
6. Authoritative NS       → Google's own DNS servers. Have the actual answer.
7. Answer returned        → 142.250.80.46, cached for TTL seconds
```

#### DNS record types explained

| Record | What it does | Example |
|--------|-------------|---------|
| `A` | Maps hostname → IPv4 address | `google.com → 142.250.80.46` |
| `AAAA` | Maps hostname → IPv6 address | `google.com → 2607:f8b0::200e` |
| `CNAME` | Alias — maps name → another name | `www.google.com → google.com` |
| `MX` | Mail server for this domain | `google.com → smtp.google.com` |
| `TXT` | Arbitrary text — used for SPF, DKIM, verification | `"v=spf1 include:..."` |
| `NS` | Which nameservers are authoritative for this domain | `google.com → ns1.google.com` |
| `PTR` | Reverse DNS — IP → hostname | `142.250.80.46 → lga34s34-in-f14.1e100.net` |
| `SRV` | Service location (host + port) | Used by Kubernetes, SIP, XMPP |
| `SOA` | Start of Authority — zone metadata | TTL, admin email, serial number |

#### DNS commands

```bash
# Basic lookup — what IP does this domain resolve to?
dig google.com
dig google.com A              # explicitly ask for A record (IPv4)
dig google.com AAAA           # IPv6
dig google.com MX             # mail servers
dig google.com TXT            # TXT records (SPF, DKIM etc.)
dig google.com NS             # nameservers
dig google.com SOA            # zone info

# Short output only (just the IP)
dig +short google.com

# Ask a specific DNS server (bypass your default)
dig google.com @8.8.8.8       # ask Google's DNS
dig google.com @1.1.1.1       # ask Cloudflare's DNS
dig google.com @192.168.1.1   # ask your local router

# Trace the full resolution chain from root
dig +trace google.com

# Reverse DNS — what domain is this IP?
dig -x 8.8.8.8

# nslookup — simpler alternative
nslookup google.com
nslookup google.com 8.8.8.8   # query specific server
```

#### /etc/hosts — override DNS locally

```bash
cat /etc/hosts
# 127.0.0.1     localhost
# 192.168.1.10  mydb.internal    # your custom entries
# 10.0.0.5      api.myapp.local

# Any entry here overrides DNS completely.
# Useful for: local dev, blocking sites, testing before DNS propagation.
```

> ⚠️ **Common DNS debugging mistake:** You change a DNS record but it's not working. The problem is almost always **TTL caching**. The old answer is cached for the TTL duration (could be 24 hours). Check the TTL: `dig +short google.com | grep -i ttl`. To force a fresh lookup: `dig +nocache google.com`.

---

### 4. HTTP — How the Web Talks

HTTP (HyperText Transfer Protocol) is the language browsers and servers use to communicate.

#### HTTP Methods — what kind of request

| Method | What it does | Example use |
|--------|-------------|-------------|
| `GET` | Read a resource | Load a page, fetch API data |
| `POST` | Create a new resource | Submit a form, create a user |
| `PUT` | Replace a resource entirely | Update a full record |
| `PATCH` | Update part of a resource | Change just the email field |
| `DELETE` | Delete a resource | Remove a record |
| `HEAD` | Like GET but returns only headers | Check if a URL exists |
| `OPTIONS` | Ask what methods are allowed | Used in CORS preflight |

#### HTTP Status Codes — what the server replied

```
2xx — Success
  200 OK              Request succeeded, here is the response
  201 Created         Resource was created (response to POST)
  204 No Content      Success, but nothing to return (response to DELETE)

3xx — Redirect
  301 Moved Permanently   Resource has a new URL forever (update bookmarks)
  302 Found               Temporary redirect (come back and check again)
  304 Not Modified        Your cached version is still valid

4xx — Client Error (YOU did something wrong)
  400 Bad Request         Your request was malformed
  401 Unauthorized        You need to authenticate (login first)
  403 Forbidden           You authenticated but don't have permission
  404 Not Found           The resource doesn't exist
  405 Method Not Allowed  You used POST but only GET is allowed
  408 Request Timeout     Server gave up waiting for your request
  429 Too Many Requests   You're being rate limited

5xx — Server Error (SERVER did something wrong)
  500 Internal Server Error   Generic server crash
  502 Bad Gateway             Server got a bad response from upstream
  503 Service Unavailable     Server is overloaded or down for maintenance
  504 Gateway Timeout         Upstream server took too long to respond
```

> 🔑 **The most important distinction:** 4xx = your fault. 5xx = their fault. A 502 Bad Gateway almost always means your app server (nginx → app) is broken. A 503 means the service is completely down or overloaded.

#### HTTP Headers — metadata about the request/response

```
Request headers (browser → server):
  Host: example.com                    ← which site you want (one server can host many)
  Accept: text/html,application/json   ← what formats you understand
  Authorization: Bearer eyJhbGci...    ← your auth token
  Content-Type: application/json       ← what format you're sending
  Cookie: session=abc123               ← your session cookie
  User-Agent: Mozilla/5.0 ...          ← what client you are
  X-Request-ID: abc-123-def            ← unique ID for tracing

Response headers (server → browser):
  Content-Type: text/html; charset=utf-8   ← what format the response is
  Content-Length: 12453                    ← how big the response is
  Cache-Control: max-age=3600              ← cache this for 1 hour
  Set-Cookie: session=abc123; HttpOnly     ← store this cookie
  Location: https://example.com/new       ← where to redirect (with 3xx)
  X-Request-ID: abc-123-def               ← echo back for tracing
```

---

### 5. Essential Tools

```bash
# ──────────────────────────────────────────────
# CONNECTIVITY — can I reach this machine?
# ──────────────────────────────────────────────

ping google.com
# Sends ICMP echo packets. Shows round-trip time.
# If ping fails: machine is unreachable, firewall blocks ICMP, or DNS failed
# ping shows latency: <1ms = same machine, ~1ms = same datacenter, ~100ms = another continent

ping -c 4 google.com        # send only 4 packets (don't run forever)
ping -i 0.2 google.com      # ping every 0.2 seconds (faster)

traceroute google.com
# Shows every router (hop) between you and the destination
# Useful for finding WHERE a connection is failing
# Each line = one router. * * * = that router doesn't respond (firewall or no ICMP)

traceroute -n google.com    # show IPs not hostnames (faster)
mtr google.com              # better traceroute — live, shows packet loss per hop

# ──────────────────────────────────────────────
# DNS — resolving names to IPs
# ──────────────────────────────────────────────

dig +short google.com       # quick: what IP?
dig google.com              # full: all the details
dig +trace google.com       # trace from root nameservers
nslookup google.com         # simpler alternative

# ──────────────────────────────────────────────
# HTTP — making web requests
# ──────────────────────────────────────────────

curl https://example.com                    # basic GET request
curl -v https://example.com                 # verbose: show all headers, TLS info
curl -I https://example.com                 # headers only (HEAD request)
curl -o /dev/null -s -w "%{http_code}" URL  # just the status code
curl -X POST -d '{"key":"val"}' -H "Content-Type: application/json" URL
curl -u username:password URL               # basic auth
curl -H "Authorization: Bearer TOKEN" URL  # bearer token

# Follow redirects
curl -L https://example.com                 # follow redirects (-L)

# Save response to file
curl -o output.html https://example.com

# Download file with progress
curl -O https://example.com/file.zip

# ──────────────────────────────────────────────
# PORTS — what's listening?
# ──────────────────────────────────────────────

ss -tulnp
# t=TCP, u=UDP, l=listening, n=numeric ports, p=process name
# Shows: what is listening on what port and which process owns it

ss -tanp              # all connections (not just listening)
ss -tn state ESTABLISHED  # only established connections

# Test if a port is open on a remote machine
nc -zv example.com 443      # netcat: -z=scan, -v=verbose
nc -zv example.com 22       # test SSH
nc -w 3 -zv example.com 80  # with 3 second timeout

telnet example.com 80       # old school but still works

# ──────────────────────────────────────────────
# INTERFACES — my network configuration
# ──────────────────────────────────────────────

ip addr show                # my IP addresses and interfaces
ip addr show eth0           # just eth0
ip route show               # routing table
ip route get 8.8.8.8        # what route would be used to reach 8.8.8.8?
```

---

### 🎯 Project

Write a script that checks connectivity to your critical services and alerts if any are down:

```bash
#!/bin/bash
# connectivity-check.sh — Check if critical services are reachable

set -euo pipefail

SERVICES=(
  "google.com:80"
  "github.com:443"
  "your-database.internal:5432"
  "your-api.example.com:443"
)

LOG=/var/log/connectivity-check.log
FAILED=0

for service in "${SERVICES[@]}"; do
  host="${service%%:*}"
  port="${service##*:}"

  if nc -zw3 "$host" "$port" 2>/dev/null; then
    echo "[$(date)] OK       $host:$port" | tee -a "$LOG"
  else
    echo "[$(date)] FAILED   $host:$port — cannot connect!" | tee -a "$LOG"
    FAILED=$((FAILED + 1))
  fi
done

if [ "$FAILED" -gt 0 ]; then
  echo "[$(date)] ALERT: $FAILED service(s) unreachable" | tee -a "$LOG"
  exit 1
fi
```

---

## 🟡 The Operator Level

---

### 1. TCP Deep Dive

TCP (Transmission Control Protocol) guarantees that data arrives correctly and in order. Understanding TCP is essential for debugging connection issues.

#### The TCP handshake — establishing a connection

```
Client                          Server
  │                               │
  │──── SYN ─────────────────────►│  "I want to connect. My seq# is 100"
  │                               │
  │◄─── SYN-ACK ─────────────────┤  "OK. My seq# is 200. Got your seq# 100."
  │                               │
  │──── ACK ─────────────────────►│  "Got your seq# 200. Connection open!"
  │                               │
  │  ← connection established →   │
  │                               │
  │──── DATA ────────────────────►│
  │◄─── ACK ──────────────────────┤
  │◄─── DATA ─────────────────────┤
  │──── ACK ────────────────────► │
```

This 3-way handshake takes **1 round trip** before any data can be sent. This is why high latency hurts performance — every new TCP connection costs 1 RTT just to establish.

#### TCP connection states

```bash
ss -tn                    # show all TCP connections with states

# States explained:
# LISTEN        — server waiting for connections
# SYN_SENT      — client sent SYN, waiting for SYN-ACK
# SYN_RECEIVED  — server got SYN, sent SYN-ACK, waiting for ACK
# ESTABLISHED   — connection fully open, data flowing
# FIN_WAIT_1    — we sent FIN, waiting for ACK
# FIN_WAIT_2    — got ACK for FIN, waiting for server's FIN
# TIME_WAIT     — waiting 2*MSL before fully closing (default: 60 seconds)
# CLOSE_WAIT    — remote side closed, we haven't yet
# LAST_ACK      — we sent FIN, waiting for final ACK
# CLOSED        — connection fully closed
```

#### TIME_WAIT — the one that confuses everyone

When a TCP connection closes, the side that initiated the close enters `TIME_WAIT` for ~60 seconds. During this time, the port combination is reserved.

```bash
# Count TIME_WAIT connections
ss -tn | grep TIME_WAIT | wc -l

# If this number is huge (thousands), you have connection churn problems:
# - Clients opening/closing connections rapidly instead of reusing them
# - Fix: enable HTTP keep-alive, use connection pooling

# Reduce TIME_WAIT duration (prod tuning)
sysctl -w net.ipv4.tcp_fin_timeout=30    # default: 60 seconds
sysctl -w net.ipv4.tcp_tw_reuse=1        # reuse TIME_WAIT connections for new ones
```

#### Packet capture with tcpdump

```bash
# Basic capture
tcpdump -i eth0                           # capture all traffic on eth0
tcpdump -i any                            # capture on all interfaces

# Filter by port
tcpdump -i eth0 port 80                   # HTTP traffic
tcpdump -i eth0 port 443                  # HTTPS (encrypted, but you see metadata)
tcpdump -i eth0 port 5432                 # PostgreSQL traffic

# Filter by host
tcpdump -i eth0 host 192.168.1.50
tcpdump -i eth0 src 192.168.1.50          # only FROM this IP
tcpdump -i eth0 dst 192.168.1.50          # only TO this IP

# Combine filters
tcpdump -i eth0 host 192.168.1.50 and port 80

# Capture SYN packets only (see connection attempts)
tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0'

# Save to file (open in Wireshark for GUI analysis)
tcpdump -i eth0 port 80 -w /tmp/capture.pcap

# Read from file
tcpdump -r /tmp/capture.pcap

# Show payload (ASCII)
tcpdump -i eth0 port 80 -A               # ASCII
tcpdump -i eth0 port 80 -X               # hex + ASCII

# Verbose output
tcpdump -i eth0 port 80 -v              # verbose
tcpdump -i eth0 port 80 -vvv            # very verbose

# Don't resolve hostnames (faster, clearer)
tcpdump -i eth0 port 80 -n
```

---

### 2. Firewalls — Controlling Traffic

#### UFW — Ubuntu's simpler firewall

```bash
# Status
ufw status                  # on/off + rules
ufw status verbose          # detailed
ufw status numbered         # with rule numbers (useful for deleting)

# Enable / disable
ufw enable                  # turn on (careful — make sure port 22 is allowed first!)
ufw disable                 # turn off
ufw reset                   # clear all rules and disable

# Allow rules
ufw allow 22/tcp            # allow SSH
ufw allow 80/tcp            # allow HTTP
ufw allow 443/tcp           # allow HTTPS
ufw allow 8080              # allow port 8080 (all protocols)
ufw allow 3000:3010/tcp     # allow port range

# Restrict by source
ufw allow from 10.0.0.0/8 to any port 5432   # postgres only from private network
ufw allow from 192.168.1.50 to any port 22   # SSH only from this IP

# Deny rules
ufw deny 3306/tcp           # block MySQL from outside
ufw deny from 1.2.3.4       # block a specific IP

# Delete rules
ufw delete allow 8080       # delete by rule description
ufw delete 3                # delete by rule number (from ufw status numbered)

# Logging
ufw logging on              # enable logging
ufw logging full            # log all packets (verbose)
# Logs go to /var/log/ufw.log
```

#### iptables — the powerful lower-level firewall

```bash
# List rules
iptables -L                         # list all chains
iptables -L -n                      # don't resolve IPs to hostnames
iptables -L -n -v                   # with packet/byte counters
iptables -L -n -v --line-numbers    # with line numbers (needed for deleting)

# The three main chains:
# INPUT   — packets destined for this machine
# OUTPUT  — packets originating from this machine
# FORWARD — packets passing through this machine (router)

# Add rules (append to end of chain)
iptables -A INPUT -p tcp --dport 80 -j ACCEPT    # allow port 80
iptables -A INPUT -p tcp --dport 22 -j ACCEPT    # allow SSH
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT  # allow return traffic
iptables -A INPUT -j DROP                        # drop everything else (put this LAST)

# Insert rules at specific position
iptables -I INPUT 1 -p tcp --dport 443 -j ACCEPT   # insert at position 1 (first)

# Block an IP
iptables -A INPUT -s 1.2.3.4 -j DROP
iptables -A INPUT -s 1.2.3.0/24 -j DROP   # block entire subnet

# Delete a rule (two methods)
iptables -D INPUT -p tcp --dport 8080 -j ACCEPT      # by rule specification
iptables -D INPUT 3                                  # by line number

# Persist rules across reboots (Ubuntu)
apt install iptables-persistent
iptables-save > /etc/iptables/rules.v4
ip6tables-save > /etc/iptables/rules.v6
```

---

### 3. TLS / HTTPS — Encrypted Communication

TLS (Transport Layer Security) encrypts all data between client and server. Without it, anyone on the network can read your traffic.

#### How TLS works (simplified)

```
1. Client says hello — "I support TLS 1.3, here are my cipher suites"

2. Server replies — "Let's use TLS 1.3 + AES-256. Here is my certificate."
   Certificate contains:
   - The server's public key
   - Who it's for (domain name)
   - Who signed it (Certificate Authority — CA)
   - Expiry date

3. Client verifies the certificate:
   - Is the domain correct? (matches what I'm connecting to?)
   - Is it signed by a trusted CA? (in my OS/browser trust store?)
   - Has it expired?
   - Has it been revoked?
   If any check fails → browser shows "Your connection is not private"

4. Key exchange — both sides create the same symmetric key
   (using asymmetric crypto — only they can generate the same key)

5. All data from now on is encrypted with the symmetric key.
```

#### Inspecting certificates

```bash
# See the certificate for a domain
openssl s_client -connect example.com:443 -servername example.com

# Just show certificate dates (expiry check)
echo | openssl s_client -connect example.com:443 2>/dev/null \
  | openssl x509 -noout -dates
# Output:
# notBefore=Jan  1 00:00:00 2024 GMT
# notAfter=Mar 31 23:59:59 2025 GMT

# Show full certificate details
echo | openssl s_client -connect example.com:443 2>/dev/null \
  | openssl x509 -noout -text

# Check certificate chain
openssl s_client -connect example.com:443 -showcerts

# Check if certificate matches domain
echo | openssl s_client -connect example.com:443 2>/dev/null \
  | openssl x509 -noout -subject

# Test TLS version supported
openssl s_client -connect example.com:443 -tls1_2   # TLS 1.2
openssl s_client -connect example.com:443 -tls1_3   # TLS 1.3
```

#### Getting free TLS certificates with Let's Encrypt

```bash
# Install certbot
apt install certbot python3-certbot-nginx

# Get certificate for nginx (automatically configures nginx)
certbot --nginx -d example.com -d www.example.com

# Get certificate only (manual nginx config)
certbot certonly --nginx -d example.com

# Test renewal (dry run — doesn't actually renew)
certbot renew --dry-run

# Force renewal
certbot renew --force-renewal

# Certificates are stored at:
# /etc/letsencrypt/live/example.com/fullchain.pem  ← the certificate
# /etc/letsencrypt/live/example.com/privkey.pem    ← the private key

# Auto-renew is set up by certbot's cron/systemd timer — check it:
systemctl list-timers | grep certbot
```

#### Self-signed certificates (for development)

```bash
# Generate a self-signed cert (NOT for production — browsers will warn)
openssl req -x509 \
  -newkey rsa:4096 \
  -keyout key.pem \
  -out cert.pem \
  -days 365 \
  -nodes \
  -subj "/C=US/ST=CA/O=Dev/CN=localhost"

# Verify the cert
openssl x509 -in cert.pem -text -noout
```

---

### 4. Load Balancing

A load balancer distributes incoming traffic across multiple backend servers. It also monitors health and removes broken servers from the pool.

#### Why you need a load balancer

```
Without load balancer:
  All users → one server → server dies → everyone is down

With load balancer:
  All users → load balancer → server1  (if server1 dies, load balancer
                            → server2   removes it and sends traffic to server2)
                            → server3
```

#### nginx as a load balancer

```nginx
# /etc/nginx/nginx.conf

# Define the pool of backend servers
upstream backend {
    # Default: round-robin (each request goes to the next server in rotation)
    server app1:3000;
    server app2:3000;
    server app3:3000;

    # Keep connections open to backend (much faster — avoids TCP handshake per request)
    keepalive 32;
}

# Least connections — send new request to the server with fewest active connections
# Better than round-robin when requests have variable processing time
upstream backend_least_conn {
    least_conn;
    server app1:3000;
    server app2:3000;
    server app3:3000;
}

# IP hash — same client always goes to same server (useful for sessions)
upstream backend_sticky {
    ip_hash;
    server app1:3000;
    server app2:3000;
}

# Weighted — send more traffic to more powerful servers
upstream backend_weighted {
    server app1:3000 weight=3;   # app1 gets 3x as many requests
    server app2:3000 weight=1;   # app2 gets 1x
}

# Health checks — mark servers down if they stop responding
upstream backend_health {
    server app1:3000;
    server app2:3000 backup;    # only use app2 if app1 is down

    # With nginx-plus: active health checks
    # health_check interval=10 fails=3 passes=2;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout 5s;    # time to connect to backend
        proxy_send_timeout 60s;      # time to send request to backend
        proxy_read_timeout 60s;      # time to wait for backend response
    }
}
```

---

### 5. Debugging

#### The systematic debugging approach

```bash
# Step 1: Can we reach the IP at all?
ping 192.168.1.50

# Step 2: Can we connect to the port?
nc -zv 192.168.1.50 80
nc -zv 192.168.1.50 443

# Step 3: Does DNS resolve correctly?
dig +short myapp.example.com
# Does it match the IP you expect?

# Step 4: Does HTTP/HTTPS work?
curl -v http://myapp.example.com
curl -v https://myapp.example.com

# Step 5: Any firewall blocking?
# On the SERVER:
ss -tulnp | grep :80       # is the service actually listening?
iptables -L -n -v           # any DROP rules?
ufw status verbose          # UFW rules?

# Step 6: Capture the actual packets
tcpdump -i eth0 host <client_ip> and port 80 -v

# Step 7: Check logs
journalctl -u nginx -f
tail -f /var/log/nginx/error.log
tail -f /var/log/nginx/access.log
```

#### Reading nginx access logs

```
192.168.1.1 - - [15/Apr/2024:10:30:00 +0000] "GET /api/users HTTP/1.1" 200 1234 "-" "curl/7.88"
│             │   │                            │    │  │    │  │         │    │
│             │   │                            │    │  │    │  │         │    └─ User-Agent
│             │   │                            │    │  │    │  └─────────── Referer
│             │   │                            │    │  └────── Body bytes sent
│             │   │                            │    └───────── Status code
│             │   │                            └────────────── Request
│             │   └─────────────────────────────────────────── Timestamp
│             └─────────────────────────────────────────────── Auth user (- = none)
└───────────────────────────────────────────────────────────── Client IP
```

---

### 🎯 Project

Build a comprehensive network monitoring script:

```bash
#!/bin/bash
# net-monitor.sh — Monitor network health and alert on issues
set -euo pipefail

log() { echo "[$(date +'%Y-%m-%dT%H:%M:%S')] $*"; }

REPORT="/tmp/net-report-$(date +%Y%m%d-%H%M%S).txt"

{
  echo "==============================="
  echo " Network Health Report"
  echo " $(hostname) — $(date)"
  echo "==============================="
  echo ""

  echo "=== Interface Status ==="
  ip addr show | grep -E "^[0-9]|inet " | awk '
    /^[0-9]/ { iface=$2 }
    /inet /  { print iface, $2 }
  '
  echo ""

  echo "=== Listening Services ==="
  ss -tulnp | grep LISTEN | awk '{print $1, $5, $7}' | sort
  echo ""

  echo "=== Connection Summary ==="
  ss -s
  echo ""

  echo "=== TIME_WAIT Count ==="
  echo "TIME_WAIT connections: $(ss -tn | grep -c TIME_WAIT || echo 0)"
  echo ""

  echo "=== DNS Check ==="
  for domain in google.com github.com; do
    ip=$(dig +short "$domain" | head -1)
    echo "  $domain → $ip"
  done
  echo ""

  echo "=== HTTP Checks ==="
  for url in https://google.com https://github.com; do
    code=$(curl -o /dev/null -s -w "%{http_code}" --max-time 5 "$url" || echo "FAIL")
    echo "  $url → HTTP $code"
  done
  echo ""

  echo "=== Recent Connection Errors (last 100 lines) ==="
  journalctl -u nginx --no-pager -n 100 2>/dev/null | grep -i "error\|fail\|refused" || echo "  None"
  echo ""

} | tee "$REPORT"

log "Report saved to $REPORT"
```

---

## 🔴 The Internals Level

---

### 1. Service Mesh & mTLS

In microservices, you have dozens of services talking to each other. A service mesh handles this automatically:

- **mTLS** — every service-to-service call is encrypted and authenticated
- **Observability** — see traffic between all services without touching code
- **Traffic control** — canary deployments, circuit breaking, retries
- **Security** — zero-trust networking inside your cluster

#### Linkerd — the simpler service mesh

```bash
# Install Linkerd CLI
curl -fsL https://run.linkerd.io/install | sh

# Pre-flight check — verify your cluster is ready
linkerd check --pre

# Install Linkerd control plane into cluster
linkerd install --crds | kubectl apply -f -
linkerd install | kubectl apply -f -

# Verify installation
linkerd check

# Inject Linkerd into your deployments
# This adds a sidecar proxy container to every pod
kubectl get deployment -n myapp -o yaml | linkerd inject - | kubectl apply -f -

# OR inject at namespace level (all new pods get the sidecar)
kubectl annotate namespace myapp linkerd.io/inject=enabled

# Launch the traffic dashboard
linkerd viz install | kubectl apply -f -
linkerd viz dashboard

# What you now get automatically:
# - All service-to-service traffic encrypted with mTLS
# - Real-time traffic metrics (success rate, latency, RPS)
# - Distributed tracing
# - Zero application code changes required
```

#### Istio — the more powerful service mesh

```bash
# Install Istio
istioctl install --set profile=demo

# Enable injection for a namespace
kubectl label namespace myapp istio-injection=enabled

# Traffic management — canary deployment (10% to new version)
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: myapp
spec:
  hosts:
  - myapp
  http:
  - route:
    - destination:
        host: myapp
        subset: v1
      weight: 90
    - destination:
        host: myapp
        subset: v2
      weight: 10
EOF

# Circuit breaking — stop sending to unhealthy services
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: myapp
spec:
  host: myapp
  trafficPolicy:
    outlierDetection:
      consecutive5xxErrors: 5         # trip circuit after 5 errors
      interval: 10s                   # check every 10 seconds
      baseEjectionTime: 30s           # eject for 30 seconds
EOF
```

---

### 2. VPC Design & Multi-Region

A VPC (Virtual Private Cloud) is your isolated network in the cloud. Getting the design right is critical for security and performance.

#### Production VPC architecture

```
Production VPC: 10.0.0.0/16  (65,536 IPs)
│
├── Availability Zone A                    ├── Availability Zone B
│   │                                      │   │
│   ├── Public Subnet: 10.0.1.0/24         │   ├── Public Subnet: 10.0.2.0/24
│   │   ├── Internet Gateway               │   │   ├── Internet Gateway
│   │   ├── Load Balancer                  │   │   └── Load Balancer
│   │   └── NAT Gateway (for private→out)  │   │
│   │                                      │   │
│   ├── Private Subnet: 10.0.11.0/24       │   ├── Private Subnet: 10.0.12.0/24
│   │   ├── App servers                    │   │   └── App servers
│   │   └── Kubernetes nodes               │   │
│   │                                      │   │
│   └── Data Subnet: 10.0.21.0/24          │   └── Data Subnet: 10.0.22.0/24
│       ├── PostgreSQL primary             │       └── PostgreSQL replica
│       └── Redis                          │
│                                          │
```

#### Rules for VPC design

```
RULE 1: NEVER put databases in public subnets.
  Public subnet = has a route to the Internet Gateway = reachable from internet.
  Data subnets should have NO route to internet (inbound or outbound).

RULE 2: Always use multiple Availability Zones.
  If your app is in only one AZ and that AZ has a power failure, you're down.
  Minimum: 2 AZs. Production standard: 3 AZs.

RULE 3: Private subnets access internet via NAT Gateway (outbound only).
  App servers need internet for: downloading packages, calling external APIs.
  NAT Gateway = outbound access without being reachable from internet.
  Cost: ~$0.045/hr per NAT Gateway (use one per AZ for HA).

RULE 4: Use security groups as firewalls for individual resources.
  App servers: accept traffic only from load balancer security group
  Databases: accept traffic only from app server security group
  Never open 0.0.0.0/0 (all internet) to databases.

RULE 5: Use VPC Flow Logs for network visibility.
  Captures metadata about all traffic (not payload).
  Essential for security investigations and network debugging.
```

#### Multi-VPC connectivity

```bash
# VPC Peering — direct connection between two VPCs
# Use for: dev/staging/prod in same account, partner account access
# Limitation: not transitive (A peers B, B peers C, but A cannot reach C through B)

# Transit Gateway — hub-and-spoke for many VPCs
# Use for: many VPCs, complex routing, centralized security
# Every VPC connects to Transit Gateway, can reach all others through it

# AWS PrivateLink — access AWS services without internet
# Without PrivateLink: EC2 → Internet Gateway → S3 (data leaves your VPC!)
# With PrivateLink: EC2 → VPC Endpoint → S3 (stays in AWS network, faster, cheaper)
# Use for: S3, DynamoDB, SSM, Secrets Manager, and 100+ other AWS services
```

---

### 3. BGP & Routing Internals

BGP (Border Gateway Protocol) is the routing protocol that makes the internet work. Every ISP, cloud provider, and large company uses BGP to advertise which IP ranges they own.

```bash
# BGP concepts you need for production:

# AS (Autonomous System) — a network under single administrative control
# AWS us-east-1 has its own AS number
# Your company can get an AS number from ARIN/RIPE if needed

# IP prefixes — BGP advertises IP ranges
# When AWS says "I own 52.94.76.0/24", all internet routers learn this
# Traffic to any IP in that range goes to AWS

# BGP in Kubernetes context:
# MetalLB — gives LoadBalancer services real IP addresses using BGP
# Calico — uses BGP for pod-to-pod routing between nodes
# BGP peer config:
cat <<EOF
# MetalLB BGP example
apiVersion: metallb.io/v1beta2
kind: BGPPeer
metadata:
  name: router
spec:
  myASN: 64500       # your AS number
  peerASN: 64501     # router's AS number
  peerAddress: 192.168.1.1
EOF

# BGP communities — tags on routes for policy control
# Example: tag a route as "do not export to other ISPs"
# Used heavily in multi-cloud and hybrid networking

# ECMP (Equal-Cost Multi-Path) — load balance across multiple paths
# Multiple routes with same cost → traffic distributed across all of them
# Used inside data centers and cloud providers for bandwidth
```

---

### 4. Kernel Networking Tuning

```bash
# ── Connection queue ──────────────────────────────────────────────────────────
# Max connections waiting to be accepted by the application process
# Default 128 is way too low for production web servers
sysctl -w net.core.somaxconn=65535
sysctl -w net.ipv4.tcp_max_syn_backlog=65535

# If your app can't accept connections fast enough, the queue fills
# New connections are then dropped → "Connection refused" for clients
# Fix: increase queue (above) OR make your app accept connections faster

# ── TIME_WAIT ─────────────────────────────────────────────────────────────────
sysctl -w net.ipv4.tcp_fin_timeout=30       # reduce from 60s to 30s
sysctl -w net.ipv4.tcp_tw_reuse=1           # reuse TIME_WAIT sockets

# ── Port range ────────────────────────────────────────────────────────────────
# Ephemeral ports used for outbound connections (client-side ports)
# Default: 32768-60999 = ~28k ports available for outbound connections
# If you have >28k simultaneous outbound connections, you run out
sysctl -w net.ipv4.ip_local_port_range="1024 65535"  # extend to ~64k

# ── Network buffers ────────────────────────────────────────────────────────────
# Larger buffers = more data in flight = better throughput for large transfers
sysctl -w net.core.rmem_max=16777216        # 16MB receive buffer max
sysctl -w net.core.wmem_max=16777216        # 16MB send buffer max
sysctl -w net.ipv4.tcp_rmem="4096 87380 16777216"
sysctl -w net.ipv4.tcp_wmem="4096 65536 16777216"

# ── TCP keep-alive ────────────────────────────────────────────────────────────
# Detect dead connections (NAT/firewalls close idle connections)
sysctl -w net.ipv4.tcp_keepalive_time=60    # start probing after 60s idle
sysctl -w net.ipv4.tcp_keepalive_intvl=10   # probe every 10s
sysctl -w net.ipv4.tcp_keepalive_probes=5   # give up after 5 missed probes

# ── Persist all settings ─────────────────────────────────────────────────────
cat >> /etc/sysctl.d/99-network-tuning.conf << 'EOF'
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_tw_reuse = 1
net.ipv4.ip_local_port_range = 1024 65535
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_keepalive_time = 60
net.ipv4.tcp_keepalive_intvl = 10
net.ipv4.tcp_keepalive_probes = 5
EOF

sysctl -p /etc/sysctl.d/99-network-tuning.conf
```

---

### 🎯 Project

Build a service mesh deployment and network diagnostic toolkit:

```bash
#!/bin/bash
# net-diagnostic.sh — Full network stack diagnostic for production
set -euo pipefail

log() { echo "[$(date +'%H:%M:%S')] $*"; }

echo "============================================"
echo " Production Network Diagnostic Report"
echo " Host: $(hostname) | Date: $(date)"
echo "============================================"
echo ""

log "=== Layer 3: IP Connectivity ==="
for host in 8.8.8.8 1.1.1.1 169.254.169.254; do
  if ping -c1 -W2 "$host" &>/dev/null; then
    echo "  REACHABLE   $host"
  else
    echo "  UNREACHABLE $host"
  fi
done

log "=== Layer 4: Port Connectivity ==="
for target in "google.com:80" "google.com:443" "8.8.8.8:53"; do
  host="${target%%:*}"; port="${target##*:}"
  if nc -zw3 "$host" "$port" &>/dev/null; then
    echo "  OPEN   $host:$port"
  else
    echo "  CLOSED $host:$port"
  fi
done

log "=== Layer 7: HTTP Checks ==="
for url in https://google.com https://github.com; do
  code=$(curl -o /dev/null -s -w "%{http_code}" --max-time 5 "$url" || echo "ERR")
  time=$(curl -o /dev/null -s -w "%{time_total}" --max-time 5 "$url" || echo "?")
  echo "  HTTP $code in ${time}s → $url"
done

log "=== DNS Resolution ==="
for domain in google.com github.com; do
  ip=$(dig +short "$domain" | head -1 || echo "FAILED")
  echo "  $domain → $ip"
done

log "=== Listening Services ==="
ss -tulnp | grep LISTEN | awk '{print "  " $1, $5, $7}' | sort

log "=== Connection Stats ==="
ss -s | head -5

log "=== Top Talkers (by connection count) ==="
ss -tanp | grep ESTABLISHED | awk '{print $5}' | \
  awk -F: '{print $1}' | sort | uniq -c | sort -rn | head -5 | \
  awk '{print "  " $1 " connections from " $2}'

log "=== Kernel Network Settings ==="
for param in net.core.somaxconn net.ipv4.tcp_tw_reuse vm.swappiness; do
  echo "  $param = $(sysctl -n $param)"
done

echo ""
echo "============================================"
echo " Diagnostic complete"
echo "============================================"
```

---

## ❌ Common Mistakes & How to Avoid Them

| Mistake | What goes wrong | How to avoid |
|---------|----------------|--------------|
| Database in public subnet | Database exposed to internet | Always put databases in private/data subnets with no internet route |
| Forgetting to `ufw allow 22` before `ufw enable` | Locked out of server via SSH | Always allow SSH before enabling firewall |
| Ignoring DNS TTL when changing records | Old IP cached for hours | Check TTL before changes. Use low TTL before planned changes. |
| `0.0.0.0:5432` in production | Postgres accessible from internet | Bind to `127.0.0.1` or private IP only |
| Trusting `X-Forwarded-For` without validation | IP spoofing in logs/security | Only trust this header from known load balancer IPs |
| Not using HTTPS everywhere | Data transmitted in plaintext | Always use TLS. Let's Encrypt is free. |
| Firewall blocks but logs don't say so | Packets silently dropped | Enable UFW logging or iptables logging to diagnose |
| High TIME_WAIT connections | Port exhaustion on outbound | Enable `tcp_tw_reuse`, use connection pooling |
| Missing health checks in load balancer | Dead server receives traffic | Always configure health checks with sensible thresholds |
| Single AZ deployment | AZ outage = total outage | Always multi-AZ for production |
| Not rotating TLS certificates | Certificate expires → HTTPS broken | Use certbot with auto-renew, monitor expiry dates |

---

## 🔥 Debugging Playbook — When Things Break

### "Connection refused"

```bash
# Connection refused = something is listening at the IP but not on that port
# OR nothing is listening at all

# Step 1: Is the service running?
systemctl status nginx
ps aux | grep nginx

# Step 2: Is it actually listening on the right port?
ss -tulnp | grep :80

# Step 3: Is there a firewall blocking?
ufw status verbose
iptables -L -n -v | grep DROP
```

### "Connection timed out"

```bash
# Timeout = packets are being dropped (firewall) or machine is unreachable

# Step 1: Can we reach the machine at all?
ping <ip>
traceroute <ip>      # where does it stop?

# Step 2: Is the port blocked by firewall on the remote machine?
# (run on the remote machine)
ufw status verbose
iptables -L -n -v

# Step 3: Capture packets — are they even arriving?
tcpdump -i eth0 host <client_ip> and port 80
# If you see SYN packets arriving but no SYN-ACK → service isn't listening or firewall
# If you see no packets at all → blocked before reaching machine
```

### "502 Bad Gateway"

```bash
# nginx got a bad response (or no response) from the backend app

# Step 1: Is the backend running?
systemctl status myapp
ps aux | grep python   # or node, java, etc.

# Step 2: Is the backend listening on the right port?
ss -tulnp | grep :3000   # whatever port your app uses

# Step 3: Can nginx reach it directly?
curl -v http://127.0.0.1:3000   # test from same machine

# Step 4: Check nginx error log
tail -f /var/log/nginx/error.log

# Step 5: Check app logs
journalctl -u myapp -f
```

### "DNS not resolving"

```bash
# Step 1: Can we resolve at all?
dig +short google.com

# Step 2: Is it this specific domain?
dig +short failing-domain.com

# Step 3: Try a different DNS server
dig +short failing-domain.com @8.8.8.8

# If it works with 8.8.8.8 but not your default:
#   → Problem with your local DNS resolver
cat /etc/resolv.conf    # what DNS servers are configured?

# Step 4: Check /etc/hosts for overrides
cat /etc/hosts | grep failing-domain

# Step 5: Is it a TTL caching problem?
dig failing-domain.com | grep TTL    # check the TTL
# If recently changed DNS: wait for TTL to expire
```

### "TLS certificate error"

```bash
# Check certificate validity
echo | openssl s_client -connect example.com:443 2>/dev/null \
  | openssl x509 -noout -dates

# Check if cert matches the domain
echo | openssl s_client -connect example.com:443 2>/dev/null \
  | openssl x509 -noout -subject

# Check certificate chain
openssl s_client -connect example.com:443 -showcerts

# Force certbot renewal
certbot renew --force-renewal
```

---

## ⚡ Quick Reference Cheatsheet

```bash
### CONNECTIVITY
ping host                       # can I reach this machine?
traceroute host                 # which route? where does it fail?
mtr host                        # live traceroute with packet loss
nc -zv host port                # is this port open?

### DNS
dig +short domain               # what IP?
dig +trace domain               # full resolution chain
dig domain @8.8.8.8             # query specific DNS server
dig -x 1.2.3.4                  # reverse DNS (IP → hostname)
cat /etc/hosts                  # local DNS overrides
cat /etc/resolv.conf            # configured DNS servers

### HTTP
curl -v https://example.com              # verbose request
curl -I https://example.com              # headers only
curl -o /dev/null -s -w "%{http_code}" URL  # just status code
curl -X POST -d '{}' -H "Content-Type: application/json" URL

### PORTS & SOCKETS
ss -tulnp                        # what's listening (+ which process)
ss -tanp                         # all connections
ss -s                            # summary stats
lsof -i :80                      # what's using port 80?

### CAPTURE TRAFFIC
tcpdump -i eth0 port 80          # capture HTTP
tcpdump -i eth0 host 1.2.3.4     # from/to specific IP
tcpdump -i eth0 -w file.pcap     # save to file

### FIREWALL
ufw status verbose               # current rules
ufw allow 443/tcp                # open HTTPS
ufw deny from 1.2.3.4            # block IP
iptables -L -n -v --line-numbers # all iptables rules

### TLS
openssl s_client -connect host:443           # inspect TLS
echo | openssl s_client -connect host:443 2>/dev/null | openssl x509 -noout -dates
certbot renew --dry-run                      # test cert renewal

### INTERFACES & ROUTING
ip addr show                     # my IPs
ip route show                    # routing table
ip route get 8.8.8.8             # which route to 8.8.8.8?

### KERNEL TUNING
sysctl net.core.somaxconn                    # connection queue size
sysctl -w net.core.somaxconn=65535           # change it
sysctl net.ipv4.tcp_fin_timeout              # TIME_WAIT duration
```

---

## 📚 Resources

| Resource | Type | Level |
|----------|------|-------|
| [Julia Evans — How DNS Works](https://wizardzines.com/zines/dns/) | Visual zine | Beginner |
| [Julia Evans — HTTP: Learn Your Browser's Language](https://wizardzines.com/zines/http/) | Visual zine | Beginner |
| [Cloudflare Learning Center](https://www.cloudflare.com/learning/) | Articles | All levels |
| [High Performance Browser Networking](https://hpbn.co) | Free book | Advanced |
| [Computer Networking: A Top-Down Approach](https://gaia.cs.umass.edu/kurose_ross/) | Textbook | Intermediate |
| [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) | Free book | Advanced |
| [TCP/IP Illustrated](https://www.amazon.com/TCP-Illustrated-Vol-Addison-Wesley-Professional/dp/0201633469) | Book | Pro |
| [eBPF Networking](https://ebpf.io) | Reference | Pro |

---

*Built for DevOps engineers*

*Every network problem has a reason. The tools are always telling you the answer — you just need to know which question to ask.*