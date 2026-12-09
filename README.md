# TryHackMeLabs_Notes

https://tryhackme.com/p/alexmartinez11?utm_campaign=social_share&utm_medium=social&utm_content=profile&cardVersion=63f93ea01b29&utm_source=copy&share_date=2026-11-29&sharerId=67cd2586bba54ff05d85f565

# TryHackMe Notes — Linux Fundamentals & Networking Basics

![Status](https://img.shields.io/badge/status-in--progress-yellow)
![Platform](https://img.shields.io/badge/platform-TryHackMe-red)
![Topic](https://img.shields.io/badge/topic-Linux%20%7C%20Networking%20%7C%20Security-blue)

Personal notes from working through TryHackMe's Linux Fundamentals series and related networking/security fundamentals. Written up for my own reference and as part of my security learning portfolio.

## Table of Contents

- [Linux Fundamentals](#linux-fundamentals-parts-13)
  - [Basic Navigation](#basic-navigation)
  - [File Operations](#file-operations)
  - [Operators](#operators)
  - [Job Control](#job-control)
  - [SSH](#remote-access--ssh)
  - [su](#switching-users--su)
  - [Filesystem Structure](#file-system-structure-the-office-building-analogy)
  - [File Transfer](#downloading--transferring-files)
  - [cron](#scheduling--cron--crontab)
  - [systemctl](#services--systemctl)
  - [Logs](#logs)
- [Networking Basics](#networking-basics)
  - [OSI Model](#osi-model-layer--devicesprotocols)
  - [Frame vs Packet](#frame-vs-packet)
  - [IP Addresses](#ip-addresses)
  - [DNS Resolution](#dns-resolution-turning-a-name-into-an-ip)
  - [HTTP Request/Response](#http-requestresponse)
  - [Status Codes](#http-status-codes)
  - [Cookies](#cookies)
  - [PHP](#php)
- [Security Concepts](#security-concepts)
  - [Input Sanitization](#input-sanitization)
  - [Caesar Cipher](#caesar-cipher)
  - [Gobuster / Hydra](#directorypassword-brute-forcing)
  - [TLS Encryption](#symmetric-vs-asymmetric-encryption-httpstls)

---

## Linux Fundamentals (Parts 1–3)

### Basic Navigation

| Command | What it does |
|---|---|
| `pwd` | Print working directory — shows where you currently are |
| `ls` | List files/folders in current directory |
| `ls -a` | Show **all** files, including hidden ones (start with `.`) |
| `ls -l` | **Long** listing — permissions, owner, size, date |
| `ls -la` | Combine both: hidden files + full details |
| `cd foldername` | Move into a folder |
| `cd` (no argument) | Go to your home directory |
| `cd ..` | Move **up** one level (parent folder) |
| `cat filename` | Print a file's contents. **No filename** = waits for typed input (press `Ctrl+C` or `Ctrl+D` to escape) |
| `clear` | Clear the terminal screen (Linux). `cls` is the Windows equivalent — doesn't work here |

### File Operations

| Command | What it does |
|---|---|
| `cp source destination` | Copy a file |
| `mv source destination` | Move or rename a file |
| `mkdir foldername` | Make a new directory |

### Operators

| Operator | Meaning |
|---|---|
| `&` | Run command in the **background**, get your prompt back immediately |
| `&&` | Run second command **only if** the first one succeeded |
| `>` | Redirect output to a file, **overwriting** existing content |
| `>>` | Redirect output to a file, **appending** to existing content |

```bash
echo "Hello" > notes.txt      # notes.txt now contains only "Hello"
echo "Again" >> notes.txt     # notes.txt now contains "Hello" then "Again"
mkdir test && cd test         # only cd's in if mkdir succeeded
sleep 100 &                   # runs in background, prompt returns instantly
```

### Job Control

- `fg` — bring a background job back to the foreground
- `bg` — resume a paused job, but keep it in the background

### Remote Access — SSH

```bash
ssh username@ip_address
```

> First connection asks to confirm the host's fingerprint — type `yes`.
> Password typing is **invisible** (no dots/asterisks) — this is normal.

### Switching Users — su

```bash
su -l username
```

- `-l` = full login as that user (own home folder, own environment)
- Without `-l`, you just change permissions but stay in the same folder/environment
- Used to access another user's files if you know their password

### File System Structure (the "office building" analogy)

| Folder | Purpose | Analogy |
|---|---|---|
| `/etc` | Configuration files for installed programs (e.g. `passwd`, `shadow`, `sudoers`) | The rulebook room |
| `/var` | Changing data, especially logs (`/var/log`) | The logbook room |
| `/root` | Home folder for the **root** user only | Manager's private office |
| `/home` | Home folder for every **regular** user (`/home/username`) | Apartment building |
| `/tmp` | Temporary scratch space, cleared on reboot, writable by anyone | Shared break room table |

- `/etc` = how things are **configured**
- `/var` = what actually **happened** (logs, activity)
- Logs specifically live in **`/var/log`**

### Downloading & Transferring Files

**`wget`** — download a file via HTTP:

```bash
wget http://example.com/file.txt
```

**`scp`** — securely copy files between machines over SSH:

```bash
scp localfile.txt user@remote_ip:/path/to/destination.txt      # local → remote
scp user@remote_ip:/path/to/remotefile.txt localfile.txt       # remote → local
```

**Serving files with Python** — turn your machine into a quick web server:

```bash
python3 -m http.server
```

- Serves files from the current directory on port `8000` by default
- Must be run in its own terminal (it occupies that terminal while running)
- Download from it elsewhere with: `wget http://<ip>:8000/filename`

### Scheduling — cron / crontab

- **Cron** = the tool that runs commands automatically on a schedule
- **Crontab** = the file/command where that schedule is defined

```bash
crontab -e
```

Format: `minute hour day month weekday command`

| Example | Meaning |
|---|---|
| `0 2 * * *` | Every day at 2:00 AM |
| `*/5 * * * *` | Every 5 minutes |
| `0 9 * * 1` | Every Monday at 9:00 AM |

`*` = "any"/"every"

> **Security note:** cron jobs are a common persistence mechanism for attackers — checking `crontab -l` is standard when investigating a compromised machine.

### Services — systemctl

Controls background programs (services) like SSH, web servers, firewalls.

| Command | What it does |
|---|---|
| `systemctl status servicename` | Check if running/stopped |
| `systemctl start servicename` | Start it |
| `systemctl stop servicename` | Stop it |
| `systemctl restart servicename` | Stop then start again |
| `systemctl enable servicename` | Auto-start on boot |
| `systemctl disable servicename` | Stop auto-starting on boot |

### Logs

- Located in `/var/log`
- OS automatically manages log size via **log rotation** (old logs archived/deleted, new ones started)
- Example services with their own logs:
  - **Apache2** (web server): **access log** (every request) and **error log** (what went wrong)
  - **fail2ban**: monitors brute-force login attempts
  - **UFW** (firewall): logs allowed/blocked traffic
- General system logs also track things like authentication attempts across the whole OS

---

## Networking Basics

### OSI Model (Layer → Devices/Protocols)

| Layer | Name | Data unit | Devices | Protocols |
|---|---|---|---|---|
| 7 | Application | Data | Hosts, web/app servers | HTTP, DNS, SMTP |
| 6 | Presentation | Data | Hosts, TLS offload | TLS, JPEG |
| 5 | Session | Data | Hosts, session gateways | NetBIOS, RPC |
| 4 | Transport | Segment | Firewalls, load balancers | TCP, UDP |
| 3 | Network | Packet | Routers, L3 switches | IP, ICMP, BGP |
| 2 | Data link | Frame | Switches, NICs, APs | Ethernet, Wi-Fi, ARP |
| 1 | Physical | Bits | Hubs, cables | Copper, fiber |

### Frame vs Packet

- **Packet** (Layer 3): has IP addresses, travels **end-to-end**, read by routers
- **Frame** (Layer 2): has MAC addresses, travels **one hop**, read by switches, rebuilt at every hop
- Encapsulation order: `Data → Segment (L4) → Packet (L3) → Frame (L2) → Bits (L1)`
- A frame is physically larger (it wraps the whole packet + its own header/trailer)

### Switch vs Router

- **Switch** (Layer 2): forwards by MAC address, same local network
- **Router** (Layer 3): forwards by IP address, between networks
- **Layer 3 switch**: does both

### IP Addresses

- A number identifying a device (or its network interface) — like a phone number, not the device itself
- **IPv4**: 32-bit, e.g. `192.168.1.25`
- **IPv6**: 128-bit, e.g. `2001:db8::1`
- **Private ranges**: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` — not routable on the internet
- **NAT** lets many private devices share one public IP

### DNS Resolution (turning a name into an IP)

1. Device checks local cache
2. Asks **recursive resolver** (ISP or `8.8.8.8` / `1.1.1.1`)
3. Resolver asks **root server** → referred to the right **TLD server**
4. TLD server refers to the **authoritative server** (nameserver) for the domain
5. Authoritative server returns the actual record (A, AAAA, or CNAME)
6. Resolver caches the answer (per its **TTL**) and returns it to your device

**CNAME record** — an alias pointing one name to another name (not directly to an IP):

```dns
www.example.com.   CNAME   example.com.
example.com.       A       93.184.216.34
```

### HTTP Request/Response

**Request:**

```http
GET / HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 Firefox/87.0
```

**Response:**

```http
HTTP/1.1 200 OK
Server: nginx/1.15.8
Content-Type: text/html

<html>...</html>
```

- Blank line separates headers from the body (not after the first line)
- **User-Agent**: tells the server what software/browser is making the request — easily faked, never fully trusted
- **nginx/Apache/IIS**: web server software that handles requests and sends responses

### HTTP Status Codes

| Range | Meaning |
|---|---|
| 2xx | Success (`200 OK`, `201 Created`) |
| 3xx | Redirect (`301 Permanent`, `302 Temporary`) |
| 4xx | Client's fault (`400`, `401`, `403`, `404`, `405`) |
| 5xx | Server's fault (`500`, `502`, `503`, `504`) |

> DNS failures happen **before** any HTTP code is possible — you get a browser-level error instead (e.g. "server not found").

### Cookies

- Small text saved by your browser at a website's request, so the site can recognize you on later requests
- `Set-Cookie:` (server → browser, saves it)
- `Cookie:` (browser → server, sent automatically on every later request)
- Usually holds a session ID, not your actual password
- Risk: stolen session cookies allow **session hijacking**

### PHP

- A server-side language — runs on the website's server, builds the HTML sent to your browser
- `$_COOKIE["name"]` reads a cookie value
- **Must sanitize user input** before displaying it (e.g. `htmlspecialchars()`) to prevent XSS

---

## Security Concepts

### Input Sanitization

Treat all user input as untrusted. Methods:

- **Escape** special characters (e.g. `html.escape()`, `htmlspecialchars()`) to prevent XSS
- **Validate** — allow only expected characters (allowlist), reject everything else
- **Parameterize** database queries (use placeholders, never concatenate raw input) to prevent SQL injection

### Caesar Cipher

- Shifts each letter by a fixed number (the "key")
- Only 26 possible keys — easily brute-forced
- **ROT13** = Caesar cipher with key 13 (self-reversing)
- Tip for solving: look at short words (likely "THE", "IS") and repeated-letter patterns to guess the key quickly

### Directory/Password Brute-Forcing

**Gobuster** — guesses hidden pages/folders on a website:

```bash
gobuster dir --url http://site.thm -w /usr/share/wordlists/dirbuster/directory-list.txt
```

- `-w` = wordlist file (one guess per line)
- Reports which guesses return something other than `404`

**Hydra** — guesses login credentials against a login form:

```bash
hydra -l admin -P passlist.txt target.thm http-post-form "/login:username=^USER^&password=^PASS^:F=incorrect" -V
```

- `-l` = single username, `-P` = password list
- `F=incorrect` = failure condition (text indicating a wrong guess)
- Demonstrates why weak/common passwords (e.g. `qwerty`) are cracked almost instantly

### Symmetric vs Asymmetric Encryption (HTTPS/TLS)

- **Asymmetric** (public/private key): used briefly during the handshake to securely agree on a shared secret
- **Symmetric** (e.g. AES): used for all actual bulk data afterward — much faster

---

## 📌 Disclaimer

These notes are for personal learning and documentation purposes only. No flags, answers, or room-specific content from TryHackMe are included, in line with their platform guidelines.
