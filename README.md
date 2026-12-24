## Hi, I'm Andi 👋

**Cybersecurity student working toward my first SOC Analyst role.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/and-ajvazi-29290a445/)

## 👨‍💻 About me

I'm studying for a Bachelor's in Cybersecurity at AAB College and have completed a 6-month cybersecurity internship. I learn by building: I set up labs, run the tools, look at what happens on the network and in the logs, and write it down here.

- 🎯 **Goal:** start as a SOC Analyst, then grow as a cybersecurity specialist
- 🔬 **Focus:** Linux, networking for security, network traffic and log analysis
- 📝 **On this GitHub:** lab write-ups, screenshots and projects

## 🔍 Featured project

### [SOC Analyst Home Lab: Detecting Network Scans](https://github.com/andajvazi0/soc-analyst-home-lab)

I scanned a CentOS Stream 9 target from Kali Linux in an isolated VirtualBox Host-only network, then investigated the activity as a defender.

| Stage | What I did | What I saw |
|-------|------------|------------|
| Normal traffic | `ping` | ICMP echo requests and replies |
| Host discovery | `nmap -sn` | A burst of ARP requests across the subnet |
| SYN scan | `nmap -sS` | Handshakes that are never completed |
| Connect scan | `nmap -sT` | Full three-way handshakes, much slower scan |
| Service detection | `nmap -sV` | SSH version visible in plain text |
| Hardening | `firewalld` | Port 9090 changed from closed to filtered |
| Log analysis | `journalctl`, `grep`, `uniq -c` | Rejected connections counted by port |

The lab ends with an **incident report**: source, target, timeline, evidence, severity and recommendation.

## 📂 Other projects

### [Linux Log Management & Backup Lab](https://github.com/andajvazi0/linux-log-management-lab)

A command-line workflow for working with application logs:

- Inspected and summarized logs with `grep`, `awk`, `sort`, `uniq` and `wc`
- Tested archives with `tar`
- Split and rebuilt files with `split` and `cat`, then verified them with `diff`
- Wrote a script that reproduces the log summary

## 🐧 Linux practice

| Topic | Commands |
|-------|----------|
| Navigation and files | `pwd`, `ls`, `cd`, `mkdir`, `touch`, `cp` |
| Searching | `find`, `locate`, `grep` |
| Text processing | `awk`, `sort`, `uniq`, `wc`, `diff` |
| Redirects and pipes | `>`, `>>`, `2>`, `tee`, `\|` |
| Users and permissions | `whoami`, `sudo`, `chmod` |
| Links | `ln`, `ln -s`, `ls -li` |
| Archiving | `tar`, `split` |
| Help and networking | `man`, `nc` |

I also recovered a forgotten root password on CentOS through GRUB (`rd.break` and `chroot`).

## 🌐 Networking practice

| Topic | What I've worked with |
|-------|-----------------------|
| Fundamentals | Network devices, interfaces and cables |
| IP addressing | Host-only lab network on `192.168.56.0/24` |
| Protocols | ARP, ICMP, TCP, SSH |
| TCP connections | Three-way handshake, `SYN`, `ACK` and `RST` flags |
| Port states | Open, closed and filtered |
| Traffic analysis | Wireshark captures and filters (`icmp`, `arp`) |
| Firewalls | Allowing and removing services with `firewalld` |

## 🛠️ Skills and tools

| Area | Tools |
|------|-------|
| Operating systems | Linux (Kali, CentOS Stream) |
| Command line | files and permissions, redirects, pipes, text processing |
| Network analysis | Wireshark, Nmap, ping |
| Defense and logs | firewalld, journalctl, grep, awk |
| Virtualization | VirtualBox |
| Version control | Git, GitHub, Markdown |
| Web basics | HTML, CSS, JavaScript |

## 💼 Experience

**Cybersecurity Intern, Sharp Group LTD** · Sept 2025 – April 2026
6-month internship in the Cyber Security Department. Recommendation letter from the CEO available on request.

## 🎓 Education

**Bachelor in Cybersecurity**, AAB College · since Oct 2026

## 📜 Certificates

**ROI Academy: Cyber Security Course** (completed March 2026)

| Module | Date |
|--------|------|
| Network Security | Oct 2025 |
| Cryptography | Nov 2025 |
| Web Security | Dec 2025 |
| System Security | Jan 2026 |
| Incident Response and Management | Feb 2026 |

**jCoders Academy: Programming**
Junior Coder (2022) · Advanced Coder (2023) · Web Fundamentals · JavaScript (2025)

[View all certificates →](certificates/README.md)

## 📚 Currently learning

- Linux in more depth
- Networking for security
- SOC analyst practice on TryHackMe
- Python

## 🗺️ Roadmap

- [x] 6-month cybersecurity internship
- [x] Network scan detection lab
- [x] Linux log management lab
- [ ] SIEM and log monitoring (Wazuh or Splunk)
- [ ] Security+
- [ ] First SOC Analyst role

---

📫 **Want to connect?** Reach me on [LinkedIn](https://www.linkedin.com/in/and-ajvazi-29290a445/).
