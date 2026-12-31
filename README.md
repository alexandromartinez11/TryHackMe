# TryHackMeLabs_Notes

https://tryhackme.com/p/alexmartinez11?utm_campaign=social_share&utm_medium=social&utm_content=profile&cardVersion=63f93ea01b29&utm_source=copy&share_date=2026-11-29&sharerId=67cd2586bba54ff05d85f565

# TryHackMe Notes — Linux, Windows CLI, PowerShell & Networking Basics

![Status](https://img.shields.io/badge/status-in--progress-yellow)
![Platform](https://img.shields.io/badge/platform-TryHackMe-red)
![Topic](https://img.shields.io/badge/topic-Linux%20%7C%20Windows%20%7C%20PowerShell%20%7C%20Networking%20%7C%20Security-blue)

Personal notes from working through TryHackMe's Linux Fundamentals series, the Windows Command Line and Windows PowerShell rooms, and related networking/security fundamentals. Written up for my own reference and as part of my security learning portfolio.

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
- [Windows Command Line](#windows-command-line)
  - [System Info](#system-info)
  - [Files & Folders](#files--folders-windows)
  - [Redirection](#redirection--and-)
  - [Network Commands](#network-commands-windows)
  - [Processes](#processes--tasklist--taskkill)
  - [Disk & System File Checks](#disk--system-file-checks)
  - [Shutdown & Restart](#shutdown--restart)
  - [Linux vs Windows](#linux-vs-windows-cheat-sheet)
- [PowerShell](#powershell)
  - [What PowerShell Is](#what-powershell-is)
  - [Cmdlets & Verb-Noun](#cmdlets--verb-noun)
  - [Finding Commands & Help](#finding-commands--help)
  - [Files & Folders (PowerShell)](#files--folders-powershell)
  - [Paths](#paths)
  - [Piping, Filtering & Sorting](#piping-filtering--sorting)
  - [System & Network Info](#system--network-info)
  - [Real-Time System Analysis](#real-time-system-analysis)
  - [Scripting & Invoke-Command](#scripting--invoke-command)
  - [CMD vs PowerShell](#cmd-vs-powershell)
  - [Common Mistakes](#common-mistakes)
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
- [Linux Shells & Scripting](#linux-shells--scripting)
  - [Types of Shells](#types-of-shells-bash-fish-zsh)
  - [Shell Scripting](#shell-scripting)
- [Networking: Core Protocols](#networking-core-protocols)
  - [Telnet](#telnet)
  - [ICMP: ping & traceroute](#icmp-ping--traceroute)
  - [DHCP (DORA)](#dhcp-dora)
  - [IP Addressing, NAT & Routing](#ip-addressing-nat--routing)
  - [FTP](#ftp--file-transfer)
  - [Email: SMTP, POP3, IMAP](#email-smtp-pop3--imap)
- [Traffic Analysis](#traffic-analysis)
  - [tcpdump](#tcpdump)
  - [Wireshark Basics](#wireshark-basics)
- [Windows Fundamentals](#windows-fundamentals)
  - [System Configuration (msconfig)](#system-configuration-msconfig)
  - [Computer Management](#computer-management)
- [Active Directory Basics](#active-directory-basics)
- [Nmap: Network Scanning](#nmap-network-scanning)
  - [Host Discovery](#host-discovery-whos-online)
  - [Port Scans](#port-scans)
  - [Choosing Which Ports](#choosing-which-ports)
  - [Service & OS Detection](#service--os-detection)
  - [Timing & Performance](#timing--performance)
  - [Verbosity & Saving Output](#verbosity--saving-output)
  - [Nmap Cheat Sheet](#nmap-cheat-sheet)
- [Cryptography Basics](#cryptography-basics)
  - [Core Terms](#core-terms)
  - [Caesar Cipher & Brute Force](#caesar-cipher--brute-force)
  - [Symmetric Encryption](#symmetric-encryption)
  - [Asymmetric Encryption](#asymmetric-encryption)
  - [Maths: XOR & Modulo](#maths-xor--modulo)
  - [RSA](#rsa)
  - [Diffie-Hellman Key Exchange](#diffie-hellman-key-exchange)
  - [Cipher Comparison](#cipher-comparison)
  - [Digital Signatures](#digital-signatures)
  - [Certificates & Chain of Trust](#certificates--chain-of-trust)
  - [SSH Keys & Authentication](#ssh-keys--authentication)
  - [PGP, OpenPGP & GPG](#pgp-openpgp--gpg)
  - [Hashing Basics](#hashing-basics)
  - [Hash Collisions & the Pigeonhole Effect](#hash-collisions--the-pigeonhole-effect)
  - [Dictionary & Brute-Force Attacks](#dictionary--brute-force-attacks)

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
> For what the fingerprint means and how to log in with a key instead, see [SSH Keys & Authentication](#ssh-keys--authentication).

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

## Windows Command Line

Notes from TryHackMe's **Windows Command Line** room. Practiced on a Windows Server VM through an Administrator Command Prompt (`cmd`).

> **Core habit:** run a command, then run `dir` to see what changed.

**Terminal tips**

- `Ctrl + C` — stop whatever is running (e.g. `ping -t`, a long `netstat`)
- `cls` — clear the screen
- `help <command>` or `<command> /?` — show help for a command
- `| more` — pipe long output through `more` so it pauses page by page (`Spacebar` = next page, `Enter` = next line)
- Typos give `'xyz' is not recognized as an internal or external command` — check spelling first (`tasklist` not `tasklinst`, `chkdsk` not `chkdk`, `taskkill` not `taskill`)
- Windows flags use a forward slash (`/FI`, `/PID`). The filter flag is `/FI` (letter **I**), not `/F1` (number one)

### System Info

| Command | What it does |
|---|---|
| `ver` | Show the Windows OS version (e.g. `Microsoft Windows [Version 10.0.xxxxx.xxxx]`) |
| `systeminfo` | Detailed OS, host name, processor, memory info |
| `hostname` | Print the machine's hostname |
| `set` | Show environment variables, including `Path=` (commands only run if they're in the Path) |
| `driverquery` | List installed drivers (long output — pipe to `more`) |

> The default prompt also shows the hostname: `user@HOSTNAME C:\path>`

### Files & Folders (Windows)

| Command | What it does | Linux equivalent |
|---|---|---|
| `dir` | List files/folders in current directory | `ls` |
| `dir /a` | Include hidden files | `ls -a` |
| `dir C:\path` | List a different folder without `cd`-ing into it | `ls /path` |
| `cd foldername` | Move into a folder | `cd` |
| `cd ..` | Move **up** one level | `cd ..` |
| `cd C:\path` | Go to an absolute path (note the colon after the drive letter) | `cd /path` |
| `tree` | Show folder structure as a tree | `tree` |
| `tree C:\path /f` | Tree including files | |
| `type filename` | Print a file's contents | `cat` |
| `type file \| more` | Show a long file one page at a time | `less` / `more` |
| `mkdir name` | Make a **folder** | `mkdir` |
| `rmdir name` | Remove an **empty** folder | `rmdir` |
| `rmdir /s /q name` | Remove a folder and everything in it, no prompts (**careful**) | `rm -rf` |
| `copy a.txt b.txt` | Duplicate a file (original stays) | `cp` |
| `copy a.txt folder` | Copy into another folder | `cp` |
| `move a.txt folder` | Relocate a file (leaves nothing behind) | `mv` |
| `move a.txt ..` | Move a file up to the parent folder | `mv` |
| `del file` / `erase file` | Delete a file — **identical commands**, no Recycle Bin | `rm` |

- `.` = current folder, `..` = parent folder
- In `dir` output, folders show `<DIR>`; files show a byte size
- Example: reading a file found with `dir C:\Treasure\Hunt` → `type C:\Treasure\Hunt\flag.txt`

### Redirection (`>` and `>>`)

Same idea as Linux. `echo` is the command that produces the text, and the arrow catches it and puts it in a file.

```cmd
echo pizza > food.txt        :: creates food.txt (or overwrites it) containing "pizza"
echo apples >> food.txt      :: adds "apples" as a new line at the end, keeps the rest
type food.txt                :: read the file back
echo pizza                   :: no arrow = just prints to screen, creates nothing
dir > list.txt               :: save a folder listing into a file
more < food.txt              :: "<" feeds a file INTO a command as input
```

| Symbol | Meaning |
|---|---|
| `>` | Write output to a file. Creates it if missing, **replaces everything** if it exists (no warning, no undo) |
| `>>` | **Append** to the end of the file. Creates it if missing. Safe when unsure |
| `<` | Read a file in as input to a command |

- File **name** ≠ file **content**: in `echo pizza > food.txt`, `food.txt` is only the label and `pizza` is what goes inside
- `mkdir` makes a folder; `echo ... > name.txt` makes a file
- Back up before overwriting: `copy food.txt food_backup.txt`

### Network Commands (Windows)

| Command | What it does |
|---|---|
| `ipconfig` | Show IP configuration |
| `ipconfig /all` | Full details, including the **Physical Address** (MAC) of each adapter |
| `getmac` | Show the MAC (physical) address of each adapter (`getmac /v` adds adapter names) |
| `ping host` | Test if a host responds (stops after 4 tries; `ping -t` runs until `Ctrl+C`) |
| `netstat` | Show network connections and listening ports (read-only, only looks at *this* machine) |
| `findstr text` | Filter output for lines containing text (like `grep`) |

**`netstat -abno`** = four flags combined:

- `-a` all connections and listening ports
- `-b` show the executable behind each connection (needs Administrator)
- `-n` show numbers instead of resolving names (faster, clearer)
- `-o` show the owning **PID**

Output columns: Proto, Local Address, Foreign Address, State (`LISTENING`, `ESTABLISHED`, `TIME_WAIT`), PID. With `-b`, the program/service name appears in brackets under each line.

- Example: port **135** → `LISTENING` → service **RpcSs** (hosted in `svchost.exe`) — the RPC Endpoint Mapper
- Match a PID to a program: `tasklist | findstr <PID>`

> A `ping` to an outside site timing out on a lab VM is normal — TryHackMe VMs are isolated with no internet access. DNS can still resolve the name even though replies never come back.

> `netstat` is a diagnostic, not an attack tool: it **reads** state on the local machine. Port scanners like `nmap` probe *other* machines. Both red and blue teams use `netstat`.

### Processes — tasklist / taskkill

| Command | What it does |
|---|---|
| `tasklist` | List running processes with **PID** (like Task Manager in text) |
| `tasklist \| more` | Page through the long output |
| `tasklist /svc` | Show which services run inside each process |
| `tasklist /?` | List all available filters |
| `tasklist /FI "imagename eq sshd.exe"` | Filter by program name |
| `tasklist /FI "pid eq 896"` | Filter by process ID |
| `tasklist /FI "services eq RpcSs"` | Filter by service name |
| `tasklist /FI "status eq running"` | Filter by state |
| `tasklist /FI "memusage gt 10000"` | Filter by memory use (KB) |
| `taskkill /PID 1516` | End the process with PID 1516 |
| `taskkill /F /PID 1516` | **Force** kill a process that won't stop |

**Filter syntax:** `/FI "field operator value"`

- `/FI` = **Fi**lter
- `imagename` = the program file behind a process (e.g. `notepad.exe`)
- Operators: `eq` equals, `ne` not equal, `gt` greater than, `lt` less than
- If nothing matches: `INFO: No tasks are running which match the specified criteria.` — the command still worked

**Workflow:** `tasklist` to find the PID → `taskkill /PID <number>` to stop it. Be careful killing processes on a live system.

### Disk & System File Checks

| Command | What it does |
|---|---|
| `chkdsk` | Check the **disk and file system** (bad sectors, broken file links). Alone, it runs in **read-only mode** — reports only |
| `chkdsk /f` | Fix file system errors |
| `chkdsk /r` | Locate bad sectors and recover data (slow; may schedule a scan on restart) |
| `sfc /scannow` | **System File Checker** — scans protected Windows system files and replaces corrupt/missing ones from a cached good copy |

- `chkdsk` runs in 3 stages: file structure, file name linkage, security descriptors. A healthy result says *"Windows has scanned the file system and found no problems."* The summary reports total disk space, space in files, bad sectors, free space, and bytes per allocation unit.
- `sfc /scannow` needs an **Administrator** prompt, and the space matters (`sfc /scannow`, not `sfc/scannow`). Results: "did not find any integrity violations" (fine), "found corrupt files and successfully repaired them", or "unable to fix some" (often needs DISM).
- **Difference:** `chkdsk` checks the *disk*; `sfc` checks *Windows' own files*.

> **Security angle:** attackers sometimes modify system files, and SFC can flag tampering. It is **not** a malware scanner, and an attacker with admin rights can also tamper with the cache it relies on, so a clean result doesn't prove the machine is safe.

### Shutdown & Restart

| Command | What it does |
|---|---|
| `shutdown /s` | Shut down |
| `shutdown /r` | **Restart** |
| `shutdown /a` | **Abort** a pending shutdown or restart |
| `shutdown /r /t 0` | Restart immediately (`/t` = delay in seconds) |

> Don't run these on a lab VM unless needed — you'd lose your session.

### Linux vs Windows Cheat Sheet

| Task | Linux | Windows |
|---|---|---|
| Where am I / list files | `pwd` / `ls` | `cd` (no argument) / `dir` |
| Read a file | `cat` | `type` |
| Copy | `cp` | `copy` |
| Move/rename | `mv` | `move` |
| Delete a file | `rm` | `del` / `erase` |
| Clear screen | `clear` | `cls` |
| Running processes | `ps` | `tasklist` |
| Kill a process | `kill <pid>` | `taskkill /PID <pid>` |
| Network connections | `netstat` / `ss` | `netstat` |
| Filter output | `grep` | `findstr` |
| Path separator | `/` | `\` |
| Command flags | `-a` | `/a` |

---

## PowerShell

Notes from TryHackMe's **Windows PowerShell** room. Connected to a Windows Server VM over SSH (it lands in CMD), then typed `powershell`. A prompt starting with `PS` means you're in PowerShell; no `PS` means you're still in CMD.

> **Core loop:** **Get** a pile of items → **pipe** `|` it to a filter → **read** the column you care about.

### What PowerShell Is

- A task automation and configuration management tool: a command-line shell **plus** a scripting language, built on the .NET framework
- **Object-based:** cmdlets return objects that keep their properties (data) and methods (actions), so there's no need to parse plain text like in CMD
- Created by Jeffrey Snover and released in 2006; **PowerShell Core** (2016) is open-source and runs on Windows, macOS, and Linux
- Ways to launch it: Start Menu search, `Win + R` → `powershell`, type `powershell` in a File Explorer address bar, Task Manager → File → Run new task, or type `powershell` from a Command Prompt

### Cmdlets & Verb-Noun

A **cmdlet** (command-let) is a built-in PowerShell command. Names follow **Verb-Noun**: an action plus the thing it acts on.

| Cmdlet | Reads as |
|---|---|
| `Get-Date` | **get** the date |
| `Get-Content` | **get** what's inside a file |
| `Set-Location` | **set** where I am |
| `New-Item` | make a **new** item |
| `Remove-Item` | **remove** an item |
| `New-LocalUser` | create a **new** local user |

- **Parameters** start with a dash and tell a cmdlet how to run, e.g. `-Path`, `-Name`, `-Property`
- Old commands like `dir`, `cd`, `type`, and `ls` still work because they're **aliases** (nicknames) for real cmdlets

### Finding Commands & Help

| Need | Command |
|---|---|
| List every command | `Get-Command` |
| Filter by type | `Get-Command -CommandType "Function"` |
| Find commands by verb | `Get-Command -Name Remove*` (`*` = anything after) |
| Learn how a cmdlet works | `Get-Help Get-Date` |
| See usage examples | `Get-Help Get-Date -examples` |
| List all aliases | `Get-Alias` |
| What a nickname really is | `Get-Alias echo` (→ `Write-Output`) |
| Search online modules | `Find-Module -Name "PowerShell*"` |
| Install a module | `Install-Module -Name "PowerShellGet"` |

> `Find-Module` and `Install-Module` need internet, so they don't work on isolated lab VMs.

**Habit:** if you don't know a command, find it with `Get-Command`, then ask `Get-Help <cmdlet> -examples`.

### Files & Folders (PowerShell)

One set of cmdlets handles both files and folders.

| Job | PowerShell | CMD | Linux |
|---|---|---|---|
| List a folder | `Get-ChildItem` | `dir` | `ls` |
| Go to a folder | `Set-Location` | `cd` | `cd` |
| Where am I | `Get-Location` | `cd` | `pwd` |
| Read a file | `Get-Content` | `type` | `cat` |
| Write text into a file | `Set-Content` | `echo > file` | `echo > file` |
| Create a file or folder | `New-Item` | `mkdir` | `mkdir` / `touch` |
| Copy | `Copy-Item` | `copy` | `cp` |
| Move | `Move-Item` | `move` | `mv` |
| Delete | `Remove-Item` | `del` / `rmdir` | `rm` |

```powershell
Get-ChildItem                                          # list the current folder
Get-ChildItem -Path C:\Users                           # list a different folder
Get-ChildItem -Recurse -Force                          # include subfolders and hidden items
Set-Location .\Documents                               # go into a folder
Set-Location ..                                        # go up one level (no space between the dots)
New-Item -Path .\practice -ItemType Directory          # make a folder
New-Item -Path .\practice\a.txt -ItemType File         # make an empty file
Set-Content -Path .\practice\a.txt -Value "hi there"   # put text in the file
Get-Content -Path .\practice\a.txt                     # read it back
Copy-Item -Path .\practice\a.txt -Destination .\practice\b.txt
Remove-Item -Path .\practice -Recurse                  # delete a folder and everything in it
```

- `-ItemType` is `Directory` or `File`
- `Get-ChildItem` lists what's **in a folder**; `Get-Content` shows what's **in a file**
- In the `Mode` column, `d` = directory and `-a` = a normal file

### Paths

A **path** is the address of a file or folder: the folders you pass through, separated by `\`.

```
C:\Users\captain\Documents\captain-cabin\ship-flag.txt
```

- **Full path:** starts at the drive (`C:\...`), works from anywhere
- **Relative path:** starts from where you are; `.` = this folder, `..` = parent folder
- `-Path` is the parameter that says which address to use

### Piping, Filtering & Sorting

The **pipe** `|` sends the output of one cmdlet into the next. In PowerShell it passes **objects**, so later cmdlets can filter on properties like size or name.

```powershell
Get-ChildItem | Sort-Object Length
Get-ChildItem | Where-Object -Property "Extension" -eq ".txt"
Get-ChildItem | Where-Object -Property "Name" -like "ship*"
Get-ChildItem | Select-Object Name,Length
Get-ChildItem | Where-Object -Property Length -gt 100
Get-ChildItem | Sort-Object Length -Descending | Select-Object -First 1      # largest file
Select-String -Path ".\file.txt" -Pattern "hat"                              # search inside a file (like grep)
```

| Cmdlet | What it does |
|---|---|
| `Sort-Object` | Order items by a property |
| `Where-Object` | Keep only items that pass a test |
| `Select-Object` | Pick columns or limit how many items |
| `Select-String` | Search for text inside files (like `grep` / `findstr`); supports regex |

**Comparison operators**

| Operator | Meaning |
|---|---|
| `-eq` | equal to |
| `-ne` | not equal to |
| `-gt` | greater than (strict) |
| `-ge` | greater than or equal to |
| `-lt` | less than (strict) |
| `-le` | less than or equal to |
| `-like` | matches a pattern (`*` = wildcard) |

> The pipeline reads like an assembly line: `Get-ChildItem | Where-Object -Property Length -gt 100` = "get all the items, pass them along, keep only those whose size is greater than 100."

**Printing just one value:** wrap the command in parentheses and add `.Property`.

```powershell
(Get-FileHash -Path .\file.txt).Hash
```

### System & Network Info

| Question | PowerShell | Old command |
|---|---|---|
| What is this computer? | `Get-ComputerInfo` | `systeminfo` |
| Who has accounts on it? | `Get-LocalUser` | `net user` |
| What's its network setup? | `Get-NetIPConfiguration` | `ipconfig` |
| What IPs does it have (including inactive)? | `Get-NetIPAddress` | `ipconfig /all` |

```powershell
Get-LocalUser | Where-Object -Property Enabled -eq True      # only enabled accounts
Get-LocalUser -Name someuser | Format-List *                 # every property, including Description
Get-ComputerInfo | Select-Object WindowsProductName          # one field from a long list
```

- `Format-List *` shows every property as `Name : Value`, so long text isn't cut off
- Checking local users is a quick security step: look for accounts that shouldn't exist, and read their descriptions

### Real-Time System Analysis

| Question | PowerShell | CMD |
|---|---|---|
| What's running? | `Get-Process` | `tasklist` |
| What background services exist? | `Get-Service` | `sc query state= all` |
| Who is it talking to? | `Get-NetTCPConnection` | `netstat -ano` |
| Has a file changed? | `Get-FileHash` | `certutil -hashfile <file> SHA256` |
| Is anything hidden in a file? | `Get-Item -Path <file> -Stream *` | `dir /r` |

```powershell
Get-Process | Where-Object -Property ProcessName -eq cmd
Get-Process -Id 1444                                         # which program owns PID 1444
Stop-Process -Id 1234                                        # PowerShell's taskkill
Get-Service | Where-Object -Property Status -eq Running
Get-NetTCPConnection | Where-Object -Property State -eq Listen
Get-FileHash -Path .\file.txt                                # default algorithm: SHA256
(Get-Service | Where-Object -Property DisplayName -like "*keyword*").Name
```

- **Services:** programs that run in the background. `Name` is the real short name; `DisplayName` is the friendly label (which can be changed or tampered with). Search by DisplayName, then read the **Name** column.
- **`Get-NetTCPConnection` columns:** LocalAddress, LocalPort, RemoteAddress, RemotePort, State (`Listen` = waiting, `Established` = active), AppliedSetting, and **OwningProcess** (the PID of the process that owns the connection)
- **Linking tools:** a connection shows a PID in `OwningProcess` → `Get-Process -Id <PID>` shows the program behind it. This is how responders spot malware phoning home.
- **File hash:** a fixed-length fingerprint of a file's contents. The same file always gives the same hash; changing even one character changes it completely. Used for integrity checks and tamper detection.
- **Alternate Data Streams (ADS):** on NTFS, a file can carry hidden extra data. `:$DATA` is the normal content; any other named stream is an ADS. Attackers can hide data this way.

### Scripting & Invoke-Command

- A **script** is a text file of commands run in order, a to-do list for the computer
- Blue team: log analysis, anomaly detection, extracting IOCs, scanning for intrusions
- Red team: enumeration, remote command execution, obfuscated scripts
- Admins: integrity checks, configuration management, enforcing security policy

**`Invoke-Command`** runs commands on a local or **remote** computer.

```powershell
Invoke-Command -FilePath c:\scripts\test.ps1 -ComputerName Server01
Invoke-Command -ComputerName Server01 -Credential Domain01\User01 -ScriptBlock { Get-Culture }
Invoke-Command -ComputerName Server01 -ScriptBlock { Get-Service }     # no credentials needed
```

- `-ComputerName` = which machine
- `-Credential` = which login to use
- `-ScriptBlock { ... }` = the command to run, inside curly braces
- Admins use it for remote management; attackers use it to run commands on machines they've reached

### CMD vs PowerShell

| Use CMD when | Use PowerShell when |
|---|---|
| You want one quick, simple command (`ping`, `ipconfig`, `netstat`) | You need to filter, sort, or count results |
| PowerShell is blocked or you only have a basic shell | You're managing users, services, or Active Directory |
| You're running an old `.bat` script | You want to automate or script something |
| You're following a guide written with classic commands | You're working with many items at once |

- CMD passes **plain text**; PowerShell passes **objects**, so filters like `Status -eq Running` work directly on real properties
- Many CMD commands also run inside PowerShell, either as programs (`ping`, `ipconfig`, `netstat`) or as aliases (`dir`, `cd`, `type`)
- Both are widely used in security work: PowerShell is built in and powerful, so attackers and defenders both rely on it

### Common Mistakes

- **Prompt has no `PS`:** you're in CMD. Type `powershell` first, or PowerShell commands will fail.
- **Placeholders are blanks:** `filename.txt` or `____` in an example must be replaced with a real name.
- **Parentheses come in pairs:** `(Get-Service ...).Name` needs the opening `(`, or you get `Unexpected token ')'`.
- **Spacing matters:** `Set-Location ..` has a space before the dots and none between them.
- **Quotes vs no quotes:** some answer boxes say to avoid quotes. The command in the terminal often still needs them.
- **Answer boxes want the result,** not the command (unless the question asks for a command).
- **Case:** PowerShell ignores case for cmdlets, parameters, `-eq`, and `-like` (`-ceq` / `-clike` are case-sensitive), but answer boxes may be strict.
- **Lab restarts change the IP:** reconnect to the new address shown in the room.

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

## Linux Shells & Scripting

Notes from the TryHackMe shell and scripting rooms. A **shell** is the program that takes the commands you type and hands them to the operating system.

### Types of Shells (Bash, Fish, Zsh)

- See which shell you're in: `echo $SHELL`
- List installed shells: `cat /etc/shells`
- Switch for the session: type the shell's name (e.g. `zsh`); make it permanent with `chsh -s /usr/bin/zsh`

| Feature | Bash (Bourne Again Shell) | Fish (Friendly Interactive Shell) | Zsh (Z Shell) |
|---|---|---|---|
| Default? | Default on most distros | Not default | Not default |
| Scripting | Widely compatible, lots of docs | Limited | Excellent (Bash-like + extras) |
| Tab completion | Basic | Advanced, suggestion-based | Extendable via plugins |
| Auto spell-correct | No | Yes | Yes |
| Syntax highlighting | No (needs plugins) | Built-in | Via plugins |
| Customization | Basic | Good (interactive tools) | Advanced (oh-my-zsh) |

- `history` shows the commands run in the current session (up/down arrows recall them)

### Shell Scripting

A **script** is a text file of commands run in order — a to-do list for the computer. Scope here is Bash scripts (`.sh`).

```bash
#!/bin/bash                 # shebang: tells the OS which interpreter to use
echo "Hey, what's your name?"
read name                   # read stores user input in a variable
echo "Welcome, $name"       # $name reads the variable back
```

- Make it runnable: `chmod +x first_script.sh`
- Run it: `./first_script.sh` (the `./` means "this directory"; without it the shell only searches `$PATH`)

**Loops** repeat a task:

```bash
#!/bin/bash
for i in {1..10}; do
  echo $i
done
```

**Conditionals** run code only when a test passes:

```bash
#!/bin/bash
read name
if [ "$name" = "Stewart" ]; then
  echo "Access granted"
else
  echo "Not authorized"
fi                          # fi closes the if block
```

- **Comments** start with `#` and are ignored when the script runs — use them to explain the tricky parts
- Scripting isn't shell-only: the same logic can be written in Python, etc.

> **Security angle:** attackers automate enumeration and exploitation with scripts; defenders automate log parsing, IOC extraction and intrusion scanning. Reading an unfamiliar script before running it is a basic safety habit.

---

## Networking: Core Protocols

Notes from the Networking Core Protocols and related rooms. These are the application-layer protocols that sit on top of TCP/IP.

### Telnet

- `telnet <ip> <port>` opens a **plain TCP connection** to any port, so you can type a request by hand and read the raw reply
- Sends everything (including passwords) in **cleartext** — SSH replaced it for real remote admin
- Still useful for banner-grabbing / checking what a service says about itself
- Always give the port; without one, telnet defaults to port 23
- Escape a stuck session with `Ctrl + ]`, then `quit`

Typing an HTTP request by hand over telnet:

```
GET / HTTP/1.1
Host: example.thm
<blank line>
```

> The blank line tells the server the request is complete. HTTP/1.1 **requires** the `Host:` line because one server can host many sites on one IP.

### ICMP: ping & traceroute

ICMP is used for network diagnostics and error reporting.

- **`ping <host>`** — sends an ICMP **Echo Request** (Type 8); a live host replies with an **Echo Reply** (Type 0). Measures round-trip time (RTT). `ping -c 4` stops after 4 packets.
- Packet sizes: Linux `ping` sends **56 bytes** of data by default → `56(84)` (56 + 8-byte ICMP header + 20-byte IP header). Windows defaults to **32 bytes**. Always read the size from the capture you're actually asked about.
- **`traceroute <host>`** (Linux) / **`tracert`** (Windows) — maps the routers along the path. It sends packets with **TTL = 1, 2, 3…**; each router that drops a packet (TTL hits 0) replies with an ICMP **Time Exceeded** (Type 11), revealing itself.
- A `* * *` line means a router didn't respond (dropped silently or blocked ICMP).

### DHCP (DORA)

DHCP auto-configures a device's network settings (IP + subnet mask, gateway, DNS). It's an application-layer protocol over UDP — **server listens on port 67, client sends from port 68**.

**DORA** — the four-step exchange:

| Step | Message | What happens |
|---|---|---|
| **D**iscover | `DHCPDISCOVER` | Client broadcasts looking for a server |
| **O**ffer | `DHCPOFFER` | Server offers an available IP |
| **R**equest | `DHCPREQUEST` | Client says it accepts the offered IP |
| **A**cknowledge | `DHCPACK` | Server confirms the lease |

- During Discover/Request the client has no IP yet, so it sends from **`0.0.0.0`** to the broadcast address **`255.255.255.255`** (and MAC broadcast `ff:ff:ff:ff:ff:ff`)

### IP Addressing, NAT & Routing

- An IPv4 address is **4 octets / 32 bits**; each octet is 0–255. Roughly 4 billion possible addresses.
- Per subnet, `.0` is the **network address** and `.255` the **broadcast address**
- A **subnet mask** (`255.255.255.0`, aka `/24`) says which part of the address is the network and which is the host. `/24` = first three octets fixed, hosts range `.1`–`.254`.
- Look up your config: `ipconfig` (Windows), `ifconfig` or `ip a s` (Linux)
- **Private ranges** (RFC 1918, not routable on the internet): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
- **NAT** lets many private devices share one public IP. The router keeps a table mapping *internal IP + port* ↔ *external IP + port*. (Sharing one public IP across devices via ports is technically **PAT / NAT overload**.) A 16-bit port field means one public IP can track **~65 thousand** connections at once.
- **Routing:** a router forwards packets toward their destination at Layer 3, usually across several hops. OSPF and similar protocols let routers share topology and pick efficient paths.

### FTP — File Transfer

- FTP transfers files between client and server; like telnet, classic FTP is **cleartext**
- Standard web/file transfer alternatives seen in these rooms: `wget http://host/file`, `scp` (over SSH), and a quick `python3 -m http.server` (serves the current directory on port 8000)

### Email: SMTP, POP3 & IMAP

| Protocol | Role |
|---|---|
| **SMTP** | **Sending** mail (client → server, and server → server) |
| **POP3** | **Receiving** — downloads mail to one device, typically removes it from the server |
| **IMAP** | **Receiving / synchronizing** — keeps mail on the server so multiple devices stay in sync |

> Like HTTP and FTP, these were designed in cleartext and have secure (TLS) variants. You can poke at them with telnet to see the raw protocol conversation.

---

## Traffic Analysis

Notes from the tcpdump, Wireshark and secure-protocols rooms. GUIs normally hide the actual protocol "conversations" — capturing traffic is the best way to understand how networks really work.

### tcpdump

Command-line packet capture, built on the `libpcap` library (C/C++, Unix; `winpcap`/`npcap` on Windows).

| Option | Meaning |
|---|---|
| `-i INTERFACE` | Capture on an interface (`-i any` = all; find names with `ip a s`) |
| `-w FILE` | Write packets to a file (use `.pcap`; nothing scrolls on screen) |
| `-r FILE` | Read packets back from a file |
| `-c COUNT` | Stop after COUNT packets (otherwise runs until `Ctrl+C`) |
| `-n` / `-nn` | Don't resolve IPs (`-n`) or IPs **and** ports (`-nn`) |
| `-v` / `-vv` / `-vvv` | Increasingly verbose output |

```bash
tcpdump -i eth0 -c 50 -v        # capture & show 50 packets on eth0, verbose
tcpdump -i wlo1 -w data.pcap    # capture to a file until Ctrl+C
tcpdump -i any -nn              # all interfaces, no name/port resolution
```

### Wireshark Basics

GUI traffic analyser. **Not** an IDS — it reads packets, it doesn't modify them or detect anomalies on its own; interpretation relies on the analyst.

**Three packet panes:**
- **Packet List** — one summary line per packet (source, destination, protocol, info)
- **Packet Details** — full protocol breakdown of the selected packet
- **Packet Bytes** — hex + ASCII of the raw packet

**Core workflow — "if you can click on it, you can filter it":**
- **Apply as Filter** (right-click a field) — filter on one value
- **Conversation Filter** — show only packets between the same two IPs/ports
- **Follow Stream** (Analyse → Follow TCP/UDP/HTTP Stream) — reconstruct the application-level exchange; client traffic is red, server blue. Great for reading cleartext usernames/passwords and transferred data.

**Display filter examples:**

```
http                       # by protocol name (also: dns, arp, ftp, smtp, dhcp...)
tcp.port == 80             # by port
ip.addr == 192.168.1.2     # by IP
```

**Useful features:** Find Packet (Edit → Find, by string/hex/regex), Mark Packet, Packet Comments, Export Objects (pull transferred files out of a capture: HTTP, SMB, TFTP…), and **Expert Info** (Analyse → Expert Information) which flags Chat/Note/Warn/Error events like checksum errors and malformed packets.

> **Decrypting TLS:** HTTPS is just HTTP over TLS, so Wireshark shows "Application Data" rather than readable HTTP. If you have the session keys (e.g. an `SSLKEYLOGFILE` / `ssl-key.log`), point Wireshark at it under *Preferences → Protocols → TLS → (Pre)-Master-Secret log filename*, and it decrypts the TLS packets — a reminder of why key material must be protected.

---

## Windows Fundamentals

Notes from the Windows Fundamentals rooms (practiced on a Windows Server VM). These are the built-in tools for inspecting and configuring the system.

### System Configuration (msconfig)

`msconfig` has five tabs:

| Tab | Purpose |
|---|---|
| General | Choose how Windows boots: Normal, Diagnostic, or Selective |
| Boot | Boot options for the OS |
| Services | Every configured service and its state (running/stopped) |
| Startup | On Windows **client** PCs, points you to Task Manager; on Windows **Server** it's empty — check the Startup folder via `Win + R` → `shell:startup` |
| Tools | Launch other admin/config utilities, with a description and the command for each |

- **Advanced System Settings** → Performance → page file (virtual memory used when RAM is full), and Startup & Recovery → crash dump type (Automatic / Kernel / Small 256 KB / Complete / None)

### Computer Management

`compmgmt.msc` groups many tools under **System Tools**, **Storage**, and **Services and Applications**:

- **Task Scheduler** — runs programs/scripts automatically on a trigger (at logon, on a schedule, or once). *Attackers abuse scheduled tasks for persistence, so it's a standard thing to check on a suspect host.*
- **Event Viewer** — the system's audit trail of logged events (under Windows Logs); used to diagnose issues and investigate activity
- **Shared Folders** — shares (including default admin shares `C$`, `ADMIN$`), current Sessions, and Open Files
- **Local Users and Groups** (`lusrmgr.msc`), **Performance Monitor** (`perfmon`), **Device Manager**
- **Disk Management** (new drives, extend/shrink partitions, drive letters) and the **Services** console (each service's real Name vs friendly DisplayName, executable path, and Startup type: Automatic / Manual / Disabled)

---

## Active Directory Basics

Notes from the Active Directory basics room (THM domain on a Windows Server lab). AD centrally manages users, computers and policy in a Windows network.

**Common device types in a domain:**

| Type | Role |
|---|---|
| Workstations | Where regular users log in and work — should never have a privileged user signed in |
| Servers | Provide services to users/other servers |
| Domain Controllers | Manage the domain; the most sensitive devices (they hold hashed passwords for every account) |

- **Organizational Units (OUs)** group objects so policy can be applied per group. A tidy setup creates separate OUs for **Workstations** and **Servers** (Domain Controllers get their own OU automatically), then moves machines out of the default Computers container.
- **Delegation of Control** lets you grant a limited admin task (e.g. "reset user passwords and force change at next logon") to a non-admin user, without handing over full rights.
- **Resetting a password with PowerShell** (useful when a delegated user can't open AD Users and Computers):

```powershell
Set-ADAccountPassword sophie -Reset -NewPassword (Read-Host -AsSecureString -Prompt 'New Password') -Verbose
Set-ADUser -ChangePasswordAtLogon $true -Identity sophie -Verbose   # force a reset at next logon
```

> **Security angle:** least privilege is the theme — delegate only the task needed, keep privileged accounts off workstations, and protect Domain Controllers above all.

---

## Nmap: Network Scanning

Notes from the TryHackMe Nmap room. **Nmap** ("Network Mapper") is a free tool that answers three questions about a network:

1. **Who's online?** Which hosts are up (`-sn`)
2. **Which ports are open?** Which TCP/UDP ports accept connections
3. **What's behind them?** Which service and version is running (`-sV`), and the OS (`-O`)

It works by sending small packets to a target and reading what comes back. Only scan machines you own or have permission to scan (e.g. TryHackMe lab machines) — scanning without permission is illegal even when a port is wide open.

> **Root vs non-root:** run Nmap as **root / `sudo`** so it can craft raw packets. Without root, Nmap falls back to the TCP **connect scan** (`-sT`), since the stealthy SYN scan needs raw-packet privileges. In the AttackBox you're already root, so you get `-sS` by default.

**Specifying targets:**

| Form | Example | Meaning |
|---|---|---|
| Range | `192.168.0.1-10` | `.1` through `.10` |
| Subnet | `192.168.0.1/24` | the whole `.0`–`.255` block |
| Hostname | `example.thm` | resolved to an IP |

> **CIDR quick math:** an IPv4 address is 32 bits. `/27` fixes the first 27 and leaves 5 host bits → 2⁵ = **32 addresses**. Counting from `.0`, `192.168.0.0/27` runs `.0`–`.31`. Likewise `/28` leaves 4 bits → 16 addresses (`.0`–`.15`).

### Host Discovery (who's online)

- **`nmap -sn <target>`** — ping scan: find live hosts *without* scanning their ports (less noisy)
- **Local network** (same Ethernet/WiFi): Nmap sends **ARP requests**; replies include the **MAC address**, which hints at the device vendor
- **Remote network** (behind a router): ARP can't cross routers, so Nmap sends ICMP echo, ICMP timestamp, a TCP SYN to 443 and a TCP ACK to 80; any reply means the host is up
- **`nmap -sL <target>`** — list scan: only lists the addresses that *would* be scanned, without scanning them (handy to confirm a target range)

### Port Scans

A **network service** is any process listening on a TCP or UDP port (web → 80/443, DNS → 53, etc.). TCP and UDP each have 65,535 ports.

| Option | Scan | How it works |
|---|---|---|
| `-sT` | TCP **connect** | Completes the full three-way handshake, then tears it down. More likely to be logged. The default for a non-root user. |
| `-sS` | TCP **SYN** (stealth) | Sends only the SYN; on a SYN-ACK it replies RST instead of finishing the handshake. Fewer logs. Default when run as root. |
| `-sU` | **UDP** | For connectionless services (DNS, DHCP, NTP, SNMP, VoIP). Closed ports reply with ICMP "port unreachable". |

> Reading the reply: a **SYN-ACK** means the port is open; a **RST-ACK** means it's closed — the same "SA = open, RA = closed" idea as in firewall labs.

### Choosing Which Ports

By default Nmap scans the **1,000 most common** ports. To change that:

| Option | What it scans |
|---|---|
| `-p 80` | a single port |
| `-p 22,80,443` | a specific list |
| `-p 1-100` | a range |
| `-p-` | **all** 65,535 ports (same as `-p1-65535`) — most thorough |
| `-F` | fast mode: the 100 most common ports |
| `--top-ports 10` | the N most common ports |
| `-p 1-1023` | the "well-known" ports |

> A common approach is a quick scan first, then `-p-` to catch anything running on an unusual port. A service on an odd port isn't hidden — a full scan still finds it.

### Service & OS Detection

Knowing a port is open doesn't tell you *what* is behind it.

| Option | Detects |
|---|---|
| `-sV` | **service & version** — adds a `VERSION` column (e.g. `OpenSSH 8.9p1`) |
| `-O` | **operating system** — an educated guess from how the host replies (not perfectly accurate) |
| `-A` | all-in-one: OS detection, version detection, traceroute and more (slower, noisier) |
| `-Pn` | **skip host discovery** — treat the host as up and scan it even if it doesn't answer pings |
| `-n` | **no reverse DNS** — don't look up a name for each IP, so the scan runs faster |

- `-sV` sends extra probes to every open port, so it's slower than a plain port scan — be patient. If it warns about `mass_dns` or seems stuck, add `-n` and rerun.
- **Why versions matter:** an exact name + version lets you look up known vulnerabilities; defenders use the same info to decide what to patch.

> **Easy to mix up:** lowercase **`-o`** is for *output* (saving, always takes a format letter) while capital **`-O`** (letter O, not zero) is *OS detection*. Likewise `-sV` must be capital V (`-sv` errors).

### Timing & Performance

| Option | Meaning |
|---|---|
| `-T<0-5>` | timing template: **0 paranoid, 1 sneaky, 2 polite, 3 normal, 4 aggressive, 5 insane** (faster = noisier). `-T3` is the default; `-T4` is fine for labs. The name form is accepted too, e.g. `-T aggressive` / `-Taggressive` |
| `--min-parallelism` / `--max-parallelism` | how many probes run at once |
| `--min-rate` / `--max-rate` | packets per second (applies to the whole scan, not per host) |
| `--host-timeout <time>` | give up on a slow host after this long (e.g. `5m`) |

> Faster scans are easier to notice and can miss ports on a lossy network, so speed is a trade-off, not a free win.

### Verbosity & Saving Output

**Seeing more while it runs:**
- **`-v`** — verbose: shows progress and reports open ports as they're found (stack it: `-vv`, or `-v2`). Useful on long scans so you can start on an open port while the rest finishes.
- **`-d`** — debugging output (up to `-d9`); rarely needed, mainly for working out why a scan is behaving oddly.

**Saving the report** (lowercase `-o` + a format letter):

| Option | Format | Good for |
|---|---|---|
| `-oN <file>` | Normal (human-readable) text | reading yourself |
| `-oX <file>` | XML | loading into other tools |
| `-oG <file>` | Grepable (one line per host) | `grep` / `awk` |
| `-oA <basename>` | All three at once | writes `.nmap`, `.xml`, `.gnmap` |

```bash
nmap -v -oN myscan.txt 10.10.10.10   # scan with progress, save normal output
cat myscan.txt                        # read the saved report back
```

> Saving scans is a good habit — it makes writing up notes and re-finding results much easier.

### Nmap Cheat Sheet

```bash
nmap -sn 192.168.0.0/24          # who's online (no port scan)
nmap -sL 192.168.0.0/24          # just list the targets
sudo nmap <ip>                   # default: 1,000 common ports, SYN scan as root
sudo nmap -p- <ip>               # all 65,535 TCP ports
sudo nmap -sU <ip>               # UDP scan
sudo nmap -sV -n -p 8008 <ip>    # service/version on one port, no DNS lookup
sudo nmap -O <ip>                # OS detection
sudo nmap -A <ip>                # OS + version + traceroute
sudo nmap -Pn <ip>               # scan even if host seems down
sudo nmap -T4 -v -oN scan.txt <ip>   # faster, verbose, saved to a file
```

> **Reading an address in a browser:** `http://IP:PORT/` — `http://` = treat it as a website, the IP = which machine, `:PORT` (a **colon**, not a slash) = which port, `/` = the main page. So a web service found on an odd port like 8008 is reached at `http://<ip>:8008/`.

---

## Cryptography Basics

Notes from the TryHackMe Cryptography Basics room. (The [Security Concepts](#security-concepts) section above has quick-reference versions of Caesar and symmetric/asymmetric; this is the fuller write-up.)

### Core Terms

| Term | Meaning |
|---|---|
| **Plaintext** | The original, readable data before encryption — a message, a document, an image, any binary data |
| **Ciphertext** | The scrambled, unreadable output after encryption. Ideally it leaks nothing but the approximate size |
| **Cipher** | The algorithm that converts plaintext ↔ ciphertext (usually designed by a mathematician) |
| **Key** | A string of bits the cipher uses to encrypt/decrypt. The cipher is public; the **key** is what stays secret (except a public key in asymmetric crypto) |
| **Encryption** | Plaintext → ciphertext, using a cipher + key |
| **Decryption** | Ciphertext → plaintext, using a cipher + key |

> A core principle: the cipher is assumed to be public knowledge. Security comes from the **key**, not from hiding the algorithm. Recovering the plaintext without the key should be practically infeasible.

### Caesar Cipher & Brute Force

One of the simplest historical ciphers (1st century BCE): **shift each letter by a fixed number** (the key).

- Plaintext `TRYHACKME`, key `3` (right shift) → `WUBKDFNPH` (T→W, R→U, …; wraps around after Z)
- Decrypt by shifting **left** by the same key

**Why it's insecure today:** there are only **25 possible keys** (a shift of 26 changes nothing), so you can brute-force it by hand — try each shift until readable text appears. Don't assume the key is 3. Messages often drop spaces, so read the output as one run of letters. Online tools (e.g. Cryptii) just try all 25 for you.

> Other historical ciphers you'll hear about: the **Vigenère** cipher (16th c.), the **Enigma** machine (WWII), and the **one-time pad** (Cold War).

### Symmetric Encryption

**One shared key** encrypts *and* decrypts — also called **private key** cryptography. Fast, but the challenge is getting the key to the other party over a secure channel (you can email a password-protected file, but emailing the password to the same mailbox defeats the point — you'd need a separate channel, e.g. in person).

> Analogy: a house key you copy for a friend. Whoever holds a copy can lock and unlock.

| Cipher | Key size | Notes |
|---|---|---|
| **DES** | 56-bit | Standard in 1977; a key was cracked in under 24 hours in 1999 — no longer secure |
| **3DES** | 168-bit (≈112-bit effective) | DES applied three times; a stop-gap, **deprecated in 2019**, may linger in legacy systems |
| **AES** | 128 / 192 / 256-bit | Standard since **2001**; the current go-to |

### Asymmetric Encryption

Uses a **pair of keys** — a **public key** to encrypt and a **private key** to decrypt — also called **public key** cryptography. You share the public key freely (post it, email it, let a server hand it over); data encrypted with it can only be opened with the matching private key, which you guard.

> Analogy: a mailbox. Anyone can drop a letter in through the slot (public key), but only the owner with the key can open it (private key).

- Examples: **RSA**, **Diffie-Hellman** (strictly a *key-exchange* protocol — two parties agree a shared secret over an open channel, then use it with symmetric crypto), and **Elliptic Curve Cryptography (ECC)**
- Typically **slower** and uses **larger keys**: RSA 2048 / 3072 / 4096-bit (2048 recommended minimum); Diffie-Hellman similar. **ECC** reaches comparable security with much shorter keys (a 256-bit ECC key ≈ a 3072-bit RSA key)
- Security rests on maths that's **easy one way, infeasible to reverse** (e.g. would take millions of years with today's tech)

> **How HTTPS/TLS uses both:** asymmetric crypto to *agree on a key*, then fast symmetric crypto for the actual data. (The next room covers how **certificates** confirm a public key really belongs to the site that claims it. *Alice* and *Bob* are the stock names for the two communicating parties.)

### Maths: XOR & Modulo

Two operations that show up throughout modern cryptography.

**XOR (exclusive OR, `⊕` or `^`)** — compares two bits, returns `1` if they **differ**, `0` if they're the same:

| A | B | A ⊕ B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

- Bit by bit: `1010 ⊕ 1100 = 0110`
- Useful properties: `A ⊕ A = 0`, `A ⊕ 0 = A`, commutative (`A ⊕ B = B ⊕ A`), associative
- **As simple symmetric encryption:** ciphertext `C = P ⊕ K`. Decrypt with `C ⊕ K = (P ⊕ K) ⊕ K = P ⊕ (K ⊕ K) = P ⊕ 0 = P`. XOR flips a plaintext bit wherever the key bit is `1`; flipping the same bits again restores them, so one operation both encrypts and decrypts. (In practice you need a key as long as the plaintext.)

> Analogy: stack the two numbers and ask of each column "are these different?" — yes = 1, no = 0. Like flipping light switches: flip the same ones again and you're back where you started.

**Modulo (`%` or `mod`)** — the **remainder** after division. `X % Y` is what's left after removing every full `Y`:

- `25 % 5 = 0`, `23 % 6 = 5`, `23 % 7 = 2`
- Clock analogy: 10 o'clock + 5 hours shows **3**, not 15 — it wraps after 12 (`15 % 12 = 3`). The result always lands in `0 … Y−1`.
- **Not reversible:** `x % 5 = 4` has infinitely many solutions for `x`. That one-way nature is why modulo underpins Diffie-Hellman and RSA.

> **Check it in Python** — `^` is XOR, `%` is modulo. Python's `int` handles arbitrarily large numbers:
> ```python
> 0b1100 ^ 0b1010    # 6, i.e. 0110
> 23 % 6             # 5
> ```

### RSA

A public-key algorithm for secure transmission over an insecure channel. Its security rests on a **one-way maths problem**: multiplying two large primes is easy, but factoring the product back into those primes is practically infeasible (real RSA uses primes of ~300 digits each; a number over ~600 digits can't be factored).

**How the keys are built** (with the room's small teaching numbers):

1. Pick two primes `p = 157`, `q = 199`
2. `n = p × q = 31243`
3. `ϕ(n) = (p − 1)(q − 1) = 156 × 198 = 30888` (count of numbers below `n` sharing no factor with it)
4. Pick `e` relatively prime to `ϕ(n)` → `e = 163`
5. Pick `d` so that `e × d mod ϕ(n) = 1` → `d = 379` (check: `163 × 379 = 61777`, and `61777 mod 30888 = 1`)
6. **Public key** = `(n, e)`; **private key** = `(n, d)`

**Using them:** encrypt `y = xᵉ mod n`, decrypt `x = yᵈ mod n`. Encrypt with the public key, decrypt with the private key.

**CTF variables to know** (crypto challenges hand you some and ask you to recover the rest):

| Letter | Meaning |
|---|---|
| `p`, `q` | the two large primes |
| `n` | `p × q` |
| `e` | public exponent (public key is `n`, `e`) |
| `d` | private exponent (private key is `n`, `d`) |
| `m` | the message (plaintext) |
| `c` | the ciphertext |

> Useful tools for RSA CTF challenges: **RsaCtfTool** and **rsatool**.

### Diffie-Hellman Key Exchange

Solves the symmetric-key sharing problem: it lets two parties **agree on a shared secret over an insecure channel**, with no pre-shared secret and without an eavesdropper learning it. The result is then used as a symmetric key.

> **Paint analogy:** both agree on a common base colour (public). Each mixes in a secret colour and sends the mixture over. Each then adds their own secret to the mixture they received — both land on the same final colour, and someone who only saw the mixtures can't un-mix them.

The steps (with small, insecure demo numbers):

1. Agree public values: a large prime `p` and generator `g` (`0 < g < p`). E.g. `p = 29`, `g = 3`
2. Each picks a **private** integer: Alice `a = 13`, Bob `b = 15`
3. Each computes a **public** key: `A = gᵃ mod p = 19`, `B = gᵇ mod p = 26`
4. They swap A and B (the "key exchange")
5. Each computes the shared secret from the *other's* public key + their *own* private key: Alice `Bᵃ mod p = 10`, Bob `Aᵇ mod p = 10` — same result `gᵃᵇ mod p`

> **Do the maths in Python**, not a basic calculator (big powers get rounded and the remainder comes out wrong). `pow(base, exp, mod)` does the power and remainder in one step:
> ```python
> pow(3, 13, 29)   # 19  (Alice's public key above)
> ```

RSA and Diffie-Hellman are often used together: **DH agrees the key, RSA proves identity** (digital signatures / authentication), which blocks a man-in-the-middle from impersonating the other party.

### Cipher Comparison

| Cipher | Type | Keys | Notes |
|---|---|---|---|
| **DES** | Symmetric | 56-bit | Broken (cracked in <24h back in 1999) |
| **3DES** | Symmetric | 168-bit (≈112 effective) | DES ×3; deprecated 2019, legacy only |
| **AES** | Symmetric | 128 / 192 / 256-bit | Current standard; fast, locks the actual data |
| **RSA** | Asymmetric | 2048–4096-bit | Encryption, key transport, **signatures**, auth |
| **Diffie-Hellman** | Asymmetric (key exchange) | 2048-bit+ | **Agrees** a shared key; not an encryption cipher |
| **ECC** | Asymmetric | ~256-bit ≈ RSA 3072 | Same security with much shorter keys |

> Rule of thumb: **RSA proves, Diffie-Hellman agrees, AES locks.** Asymmetric sets things up (identity + key agreement), symmetric does the bulk encryption because it's faster.

### Digital Signatures

Prove a message/document's **authenticity** (who made it) and **integrity** (that it wasn't changed) using asymmetric crypto — the reverse direction of encryption:

- You **sign with your private key**; anyone **verifies with your public key**. Only you hold the private key, so a valid signature proves it was you.
- In practice you sign a **hash** of the document (not the whole thing) and send both. The recipient decrypts the hash with your public key and compares it to the hash of the file they received — a match proves integrity.
- This is *not* the same as pasting an image of a signature onto a document — that proves nothing, since anyone can copy an image.

**Which key does what** (easy to mix up):

| Goal | Key used first | Key used second |
|---|---|---|
| **Sign** | Your **private** key signs | Your **public** key verifies |
| **Encrypt** | Recipient's **public** key locks | Recipient's **private** key unlocks |

> If even one letter of the document changes after signing, its hash no longer matches the signed one and verification fails. (More on hashes in [Hashing Basics](#hashing-basics).)

### Certificates & Chain of Trust

How your browser knows the server really is the real `tryhackme.com` — **certificates**.

- A certificate states the server's identity and is backed by a **chain of trust**: the site's cert is signed by an organisation, trusted by a **Certificate Authority (CA)**, which your device/OS/browser already trusts (root CAs are shipped and trusted from install time).
- The chain, step by step: your browser trusts the **root CA** → the CA vouches for the organisation that signed the cert → that signature vouches for the site.
- For HTTPS you need a **TLS certificate**: buy one from a CA for an annual fee, or get one free from **Let's Encrypt** for domains you own.

> **ID-card analogy:** a certificate is a website's ID card, and the CA is the DMV that issues and vouches for it. Your browser trusts the DMV, so it trusts the ID.

### SSH Keys & Authentication

SSH checks identity in **both directions**: the server proves who it is, then you prove who you are.

**1. Authenticating the server.** On a first connection, SSH shows the server's **public key fingerprint** and asks if you want to continue. Answering `yes` saves the key in `known_hosts`, and later connections are silent. If the server ever presents a *different* key, SSH warns you: it may have been rebuilt, or it could be a **man-in-the-middle (MITM)** pretending to be the server. Only say `yes` to a fingerprint you trust.

**2. Authenticating the client.** Either a password or, better, a **key pair**:

1. Your **public** key is already in the server's `~/.ssh/authorized_keys`
2. Your machine signs data unique to that connection with your **private** key
3. The server verifies the signature with your public key — if it's valid, you're in

The private key is never sent, so there's no password to steal on the way.

> **Padlock analogy:** the public key is a padlock you can put on any server. The private key is the only thing that opens it, and it stays with you.

**Commands to remember:**

```bash
ssh-keygen -t ed25519          # make a key pair
ssh-copy-id user@host          # put your public key on the server
chmod 600 id_ed25519           # lock down the private key (owner read/write only)
ssh -i id_ed25519 user@host    # log in with the key
```

**Files to remember** (in `~/.ssh`):

| File | Where | What it is |
|---|---|---|
| `id_ed25519` | Your machine | **Private** key — never share it |
| `id_ed25519.pub` | Your machine | **Public** key — safe to share |
| `known_hosts` | Your machine | Servers you've already trusted |
| `authorized_keys` | The server | Public keys allowed to log in |

**Key algorithms** (just recognise the names):

| Name | What it is |
|---|---|
| **RSA** | The older classic, with long keys |
| **DSA** | Designed only for signatures; obsolete, and removed from recent OpenSSH |
| **ECDSA** | DSA with elliptic curves, so smaller keys for the same security |
| **Ed25519** | Modern elliptic-curve signatures (EdDSA on Curve25519); short, fast keys |
| **ECDSA-SK / Ed25519-SK** | **S**ecurity **K**ey versions, backed by a hardware key |

> The room says SSH keys are RSA by default. Since **OpenSSH 9.5**, `ssh-keygen` defaults to **Ed25519**. Using `-t` removes the guesswork.

**Looking after the private key:**

- SSH refuses to use a private key that other users can read, which is why you need `chmod 600`
- A **passphrase** encrypts the key file on your own machine. It's never sent to the server
- To identify a key, run `ssh-keygen -l -f <keyfile>` and read the type in brackets. The file's header line can also name it, but `BEGIN OPENSSH PRIVATE KEY` doesn't tell you the algorithm

> **Upgrading a shell (CTFs / authorised labs only):** a basic reverse shell is unstable. If you can write to the user's `~/.ssh/authorized_keys`, adding your own public key lets you log in over SSH for a full, stable shell. **Defence:** keep `~/.ssh` writable only by its owner, and watch `authorized_keys` for unexpected entries.

### PGP, OpenPGP & GPG

Three names that sound the same:

| Name | What it is |
|---|---|
| **PGP** (Pretty Good Privacy) | The original encryption software |
| **OpenPGP** | The open **standard** based on it |
| **GnuPG / GPG** | The free, open-source **tool** that implements OpenPGP — the one you actually run |

Used to **encrypt** files and emails (confidentiality) and to **sign** them (authenticity + integrity).

- Others encrypt to you with your **public** key, and you decrypt with your **private** key
- GPG keeps its keys in a **keyring**. You `--import` a key before you can use it
- Private keys can be protected with a **passphrase**, as with SSH keys. Keep a secure backup: if you lose the private key, you can't read your messages

> **Analogy:** importing puts a key on your key ring; decrypting uses it to open the box.

| Command | What it does |
|---|---|
| `gpg --full-gen-key` | Make a new key pair (asks for algorithm, expiry, name, email) |
| `gpg --import <keyfile>` | Add a key to your keyring |
| `gpg --list-secret-keys` | Show the private keys you hold |
| `gpg --encrypt -r <name> <file>` | Encrypt a file for recipient `<name>` |
| `gpg --decrypt <file>` | Decrypt a file and print the result |
| `gpg --sign <file>` | Sign a file (the output contains both file and signature) |
| `gpg --detach-sign <file>` | Make a separate `.sig` signature file |
| `gpg --verify <file.sig> <file>` | Check a separate signature against the file |

**Typical flow on a new computer:**

```bash
gpg --import backup.key                    # 1. load your private key
gpg --decrypt confidential_message.gpg     # 2. read the message
```

> `No secret key` means the matching private key isn't in your keyring. Check with `gpg --list-secret-keys`.

### Hashing Basics

A **hash** (or *digest*) is a **fingerprint for data**. Put in anything, from a password to a whole movie, and get back a short value that's always the same length.

- **One way:** quick to compute, impractical to reverse. There is no key
- **Same in, same out:** the same input always gives the same hash
- **Avalanche effect:** change a single bit and the whole hash changes. `T` (`01010100`) and `U` (`01010101`) differ by one bit, but their hashes look nothing alike

| | Encryption | Hashing |
|---|---|---|
| **Key?** | Yes | No |
| **Reversible?** | Yes, with the key | No |
| **Output size** | Grows with the input | Fixed |
| **Used for** | Keeping data secret | Checking data |

> **One line to memorise:** encryption hides data so you can get it back; hashing fingerprints data so you can check it.

**Why it matters:**

- **Passwords:** good sites store the *hash*, not the password. At login they hash what you typed and compare
- **File integrity:** if the hash changed, the file changed

**Reading a hash.** The output is really raw bytes, usually shown as **hexadecimal** or **base64**. One hex digit covers 4 bits, so **each byte = two hex digits** (`01010100` → `0101` `0100` → `54`). That means you can often guess the algorithm from the length:

| Algorithm | Bits | Hex characters | Status |
|---|---|---|---|
| **MD5** | 128 | 32 | **Broken** — collisions can be engineered |
| **SHA-1** | 160 | 40 | **Broken** — collisions can be engineered |
| **SHA-256** | 256 | 64 | Safe for integrity checks |
| **SHA-512** | 512 | 128 | Safe for integrity checks |

> For **passwords**, use a hash built to be *slow*, such as **bcrypt** or **Argon2**. SHA-256 is fast, which helps anyone guessing passwords.

```bash
md5sum file.txt        # MD5
sha1sum file.txt       # SHA-1
sha256sum file.txt     # SHA-256
sha512sum file.txt     # SHA-512
hexdump -C file.txt    # show the file's raw bytes in hex
```

### Hash Collisions & the Pigeonhole Effect

A **collision** is when two *different* inputs give the *same* hash.

**The pigeonhole effect:** with more pigeons than holes, some have to share. Put 21 pigeons in 16 holes and at least one hole holds two or more.

- **Pigeons** = everything you could hash (endless)
- **Holes** = the possible hash values (limited)
- **Two pigeons in one hole** = a collision

So collisions can't be avoided completely. A good hash has so many holes that you'd practically never hit one.

**How many holes?** `2^(number of bits)`:

- 4-bit hash: 2⁴ = **16** values, so collisions happen all the time
- SHA-256: **2²⁵⁶** values, a number with 78 digits

**Accidental vs engineered:** a rare accidental collision is expected in theory. A hash is **broken** when attackers can create collisions *on purpose*, as with MD5 and SHA-1. The room notes that no one has made a single collision that fools both at once, but you still shouldn't trust either for passwords or data.

### Dictionary & Brute-Force Attacks

Two ways to guess a password:

- **Brute force** — try *every* possible combination. Guaranteed eventually, but can take astronomically long for a long password.
- **Dictionary attack** — try a **list of likely passwords** (common words, leaked passwords) instead of all combinations. Much faster, because people reuse weak, common passwords. A famous wordlist is **`rockyou.txt`**; common tools are **John the Ripper** (cracking hashes offline) and **Hydra** (guessing against a live login).

> **Defences:** long, unique passwords (not dictionary words), limit login attempts / lockouts, and multi-factor authentication (MFA).

---

## 📌 Disclaimer

These notes are for personal learning and documentation purposes only. No flags, answers, or room-specific content from TryHackMe are included, in line with their platform guidelines. - Alex
