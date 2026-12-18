# 🛡️ Linux, Networking & Nmap Cheat Sheet

A quick reference of the commands and concepts I'm learning during my Advanced Diploma in Information Security. I update it as I practice in my home lab.

> ⚠️ **Disclaimer:** For educational use only. Run these commands only on systems and networks you own or have written permission to test.

## 📑 Contents
1. [Linux basics](#1-linux-basics)
2. [Networking basics](#2-networking-basics)
3. [Nmap](#3-nmap)
4. [Wireshark filters](#4-wireshark-filters)
5. [Safe places to practice](#5-safe-places-to-practice)
6. [Learning resources](#6-learning-resources)

---

## 1. Linux basics

### Navigation and files
| Command | What it does |
|---|---|
| `pwd` | Show current directory |
| `ls -la` | List all files (including hidden) with details |
| `cd <folder>` | Change directory |
| `cd ..` | Go up one directory |
| `mkdir <name>` | Create a folder |
| `touch <file>` | Create an empty file |
| `cp <src> <dest>` | Copy a file |
| `mv <src> <dest>` | Move or rename a file |
| `rm <file>` | Delete a file |
| `rm -r <folder>` | Delete a folder and its contents |

### Viewing and searching
| Command | What it does |
|---|---|
| `cat <file>` | Display a file |
| `less <file>` | Scroll through a file |
| `head -n 10 <file>` | Show first 10 lines |
| `tail -n 10 <file>` | Show last 10 lines |
| `tail -f <file>` | Follow a file live (useful for logs) |
| `grep "text" <file>` | Search for text in a file |
| `grep -ri "text" <folder>` | Search recursively, ignoring case |
| `find / -name "<file>"` | Find a file by name |
| `wc -l <file>` | Count lines |

### Permissions and users
| Command | What it does |
|---|---|
| `ls -l` | Show permissions (r = read, w = write, x = execute) |
| `chmod +x <file>` | Make a file executable |
| `chmod 644 <file>` | Owner read/write, others read only |
| `chown user:group <file>` | Change file owner |
| `whoami` | Show current user |
| `id` | Show user and group IDs |
| `sudo <command>` | Run a command with admin rights |
| `passwd` | Change your password |

### Processes and system
| Command | What it does |
|---|---|
| `ps aux` | List running processes |
| `top` | Live view of processes |
| `kill <PID>` | Stop a process |
| `df -h` | Show disk space |
| `free -h` | Show memory usage |
| `uname -a` | Show system and kernel info |
| `history` | Show previous commands |

### Packages (Debian/Kali/Ubuntu)
| Command | What it does |
|---|---|
| `sudo apt update` | Refresh package list |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install <package>` | Install a package |

### Network commands
| Command | What it does |
|---|---|
| `ip a` | Show interfaces and IP addresses |
| `ip route` | Show routing table |
| `ping <host>` | Check if a host responds |
| `traceroute <host>` | Show the path packets take |
| `ss -tuln` | List listening TCP/UDP ports |
| `nslookup <domain>` | DNS lookup |
| `dig <domain>` | Detailed DNS lookup |
| `curl <url>` | Fetch a web page from the terminal |

---

## 2. Networking basics

### OSI model
| Layer | Name | Example |
|---|---|---|
| 7 | Application | HTTP, DNS, FTP |
| 6 | Presentation | TLS/SSL, encoding |
| 5 | Session | Session management |
| 4 | Transport | TCP, UDP |
| 3 | Network | IP, ICMP |
| 2 | Data Link | Ethernet, MAC addresses |
| 1 | Physical | Cables, Wi-Fi signals |

### TCP vs UDP
| | TCP | UDP |
|---|---|---|
| Connection | Connection-based (3-way handshake) | Connectionless |
| Reliability | Reliable, ordered | No guarantee |
| Speed | Slower | Faster |
| Used for | Web, email, SSH | DNS, streaming, VoIP |

**TCP 3-way handshake:** SYN → SYN/ACK → ACK

### Common ports
| Port | Service |
|---|---|
| 20/21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67/68 | DHCP |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 445 | SMB |
| 3306 | MySQL |
| 3389 | RDP |

### Private IP ranges
- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

---

## 3. Nmap

### Host discovery
| Command | What it does |
|---|---|
| `nmap -sn 192.168.1.0/24` | Find live hosts without port scanning |
| `nmap -Pn <target>` | Skip host discovery (treat host as up) |
| `nmap -iL targets.txt` | Scan targets listed in a file |

### Scan types
| Command | What it does |
|---|---|
| `nmap <target>` | Default scan of the top 1000 ports |
| `nmap -sS <target>` | TCP SYN ("stealth") scan, needs root |
| `nmap -sT <target>` | TCP connect scan, no root needed |
| `nmap -sU <target>` | UDP scan (slow) |

### Port selection
| Command | What it does |
|---|---|
| `nmap -p 80 <target>` | Scan one port |
| `nmap -p 22,80,443 <target>` | Scan specific ports |
| `nmap -p 1-1000 <target>` | Scan a port range |
| `nmap -p- <target>` | Scan all 65535 ports |
| `nmap -F <target>` | Fast scan (top 100 ports) |
| `nmap --top-ports 50 <target>` | Scan the 50 most common ports |

### Detection
| Command | What it does |
|---|---|
| `nmap -sV <target>` | Detect service versions |
| `nmap -O <target>` | Guess the operating system |
| `nmap -A <target>` | Aggressive: OS, versions, scripts, traceroute |
| `nmap -sC <target>` | Run default NSE scripts |

### Timing and output
| Command | What it does |
|---|---|
| `nmap -T4 <target>` | Faster timing (T0 slowest to T5 fastest) |
| `nmap -v <target>` | Verbose output |
| `nmap -oN scan.txt <target>` | Save output as normal text |
| `nmap -oX scan.xml <target>` | Save output as XML |
| `nmap -oA scan <target>` | Save in all formats |

### Nmap Scripting Engine (NSE)
| Command | What it does |
|---|---|
| `nmap --script default <target>` | Run default scripts |
| `nmap --script vuln <target>` | Check for known vulnerabilities |
| `nmap --script http-title <target>` | Get web page titles |

### Port states
| State | Meaning |
|---|---|
| open | A service is listening |
| closed | Reachable, but nothing is listening |
| filtered | A firewall is blocking, state unknown |

### Example workflow
```bash
# 1. Find live hosts in my lab network
nmap -sn 192.168.56.0/24

# 2. Scan one host for services
nmap -sV -T4 192.168.56.101

# 3. Save results
nmap -sV -oN lab-scan.txt 192.168.56.101
```

---

## 4. Wireshark filters

### Display filters
| Filter | What it shows |
|---|---|
| `ip.addr == 192.168.1.10` | Traffic to or from this IP |
| `ip.src == 192.168.1.10` | Traffic from this IP |
| `tcp.port == 80` | TCP traffic on port 80 |
| `http` | HTTP traffic |
| `dns` | DNS queries and responses |
| `icmp` | Ping traffic |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | TCP SYN packets (scan detection) |
| `frame contains "password"` | Packets containing a word (lab use) |
| `!arp` | Hide ARP traffic |

---

## 5. Safe places to practice
- 🖥️ **My own home lab:** Kali Linux + Metasploitable or DVWA in VirtualBox on a host-only network
- 🌐 **scanme.nmap.org:** a host the Nmap project allows people to scan lightly
- 🎯 **TryHackMe** and **Hack The Box:** legal, guided labs
- 🚩 **PicoCTF:** beginner-friendly CTF challenges

## 6. Learning resources
- Nmap official docs: https://nmap.org/book/
- Linux Journey: https://linuxjourney.com
- TryHackMe: https://tryhackme.com
- OWASP Top 10: https://owasp.org/www-project-top-ten/

---

## 📝 Notes
This cheat sheet grows as I learn. Next additions: Burp Suite basics, Python scripting for security, and write-ups of labs I complete.
