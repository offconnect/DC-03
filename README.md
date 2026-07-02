Here's a professional **GitHub README.md** that documents your entire workflow in a clean, portfolio-ready format.

# DC-03 CTF Walkthrough

> A complete walkthrough of the **DC-03 Capture The Flag (CTF)** machine, demonstrating a structured penetration testing methodology from reconnaissance to privilege escalation.

---

## 📖 Overview

This repository documents my approach to solving the **DC-03 CTF Machine** by following a systematic penetration testing methodology. The challenge involved identifying the attack surface, enumerating a Joomla CMS instance, gaining initial access through authenticated exploitation, performing Linux enumeration, and escalating privileges to obtain **root access**.

The objective was not only to capture the flag but also to practice real-world penetration testing techniques, emphasizing the importance of thorough enumeration and methodical exploitation.

---

# 🎯 Objective

* Perform reconnaissance on the target.
* Enumerate hidden resources.
* Identify the web application.
* Gain authenticated access.
* Obtain an initial shell.
* Perform local system enumeration.
* Escalate privileges.
* Obtain root access.

---

# ⚙️ Environment

| Category         | Details                                 |
| ---------------- | --------------------------------------- |
| Target           | DC-03                                   |
| Platform         | Capture The Flag (CTF)                  |
| Operating System | Linux                                   |
| Attack Type      | Web Exploitation & Privilege Escalation |

---

# 🛠️ Tools Used

| Tool                           | Purpose                                  |
| ------------------------------ | ---------------------------------------- |
| Nmap                           | Network scanning and service enumeration |
| Nmap NSE                       | Joomla authentication enumeration        |
| Gobuster                       | Directory brute-forcing                  |
| Joomla CMS                     | Target web application                   |
| PHP Reverse Shell              | Initial shell access                     |
| Netcat                         | Reverse shell listener                   |
| Linux Terminal                 | Local enumeration                        |
| GHDB (Google Hacking Database) | Exploit research                         |

---

# 📌 Methodology

## Phase 1 — Reconnaissance

The engagement began with network reconnaissance to identify exposed services and potential attack vectors.

### Initial Scan

```bash
nmap <Target-IP>
```

### Observation

* No immediately useful attack vector was identified.
* Enumeration shifted toward the web application.

---

## Phase 2 — Directory Enumeration

Hidden directories and files were enumerated using **Gobuster**.

### Tool

```
Gobuster
```

### Purpose

* Discover hidden directories
* Identify web technologies
* Locate administrative interfaces

### Result

Directory brute-forcing revealed that the target was running **Joomla CMS**.

---

## Phase 3 — Joomla Enumeration

After identifying Joomla, further enumeration was performed using the Nmap NSE brute-force script.

### Command

```bash
nmap --script=http-joomla-brute.nse <Target-IP>
```

### Purpose

* Enumerate Joomla administrator credentials

### Result

Successfully recovered:

* Administrator Username
* Administrator Password

These credentials provided authenticated access to the Joomla Administration Panel.

---

## Phase 4 — Initial Access

After logging into Joomla, a PHP Reverse Shell payload was uploaded.

### Login

* Joomla Administrator Panel

### Payload

* PHP Reverse Shell

Before triggering the payload, a Netcat listener was started.

### Listener

```bash
nc -lnvp 4444
```

After executing the payload, the reverse shell connected back to the attacking machine.

### Result

* Initial shell access obtained.

---

## Phase 5 — Local Enumeration

With shell access established, local enumeration was performed.

### Command

```bash
lsb_release -a
```

### Purpose

Identify:

* Linux Distribution
* Version
* Release
* Operating System Information

### Result

The operating system version was successfully identified.

This information became the basis for privilege escalation.

---

## Phase 6 — Privilege Escalation

The discovered operating system version was researched for publicly available exploits.

### Resource Used

* Google Hacking Database (GHDB)

A suitable exploit matching the detected environment was identified and executed.

### Result

* Successfully escalated privileges.
* Obtained **root access**.

---

# 🔄 Attack Flow

```text
Reconnaissance
        │
        ▼
Directory Enumeration
(Gobuster)
        │
        ▼
Joomla CMS Identified
        │
        ▼
Joomla Enumeration
(Nmap NSE)
        │
        ▼
Administrator Credentials Found
        │
        ▼
Joomla Admin Login
        │
        ▼
PHP Reverse Shell Upload
        │
        ▼
Netcat Listener
(nc -lnvp 4444)
        │
        ▼
Initial Shell Access
        │
        ▼
Linux Enumeration
(lsb_release -a)
        │
        ▼
Operating System Version
Identified
        │
        ▼
Exploit Research
(GHDB)
        │
        ▼
Privilege Escalation
        │
        ▼
ROOT ACCESS
```

---

# 💻 Commands Used

## Network Scan

```bash
nmap <Target-IP>
```

---

## Joomla Credential Enumeration

```bash
nmap --script=http-joomla-brute.nse <Target-IP>
```

---

## Netcat Listener

```bash
nc -lnvp 4444
```

---

## Linux Enumeration

```bash
lsb_release -a
```

---

# 🎓 Skills Demonstrated

* Reconnaissance
* Information Gathering
* Directory Enumeration
* Web Application Enumeration
* Joomla CMS Enumeration
* Credential Discovery
* Nmap NSE Scripting
* Authenticated Exploitation
* PHP Reverse Shell Deployment
* Reverse Shell Handling
* Linux Enumeration
* Privilege Escalation
* Exploit Research
* Post-Exploitation
* Penetration Testing Methodology

---

# 📚 Key Takeaways

* Enumeration is the most important phase of penetration testing.
* Hidden directories can reveal valuable information about the target.
* CMS-specific enumeration can expose authentication weaknesses.
* Authenticated access can quickly lead to code execution when upload functionality is available.
* Local enumeration is essential for identifying privilege escalation opportunities.
* Public exploit databases can help identify vulnerabilities affecting specific operating system versions.
* A structured methodology significantly improves the likelihood of successful exploitation.

---

# ⚠️ Disclaimer

This repository is created **solely for educational purposes**. All techniques demonstrated were performed against the **DC-03 Capture The Flag (CTF)** machine in a controlled and legal environment. The information provided here is intended to help students, researchers, and cybersecurity professionals learn penetration testing methodologies responsibly. Unauthorized use of these techniques against systems without explicit permission is illegal and unethical.
