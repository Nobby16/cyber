# QIYAS Cybersecurity Labs — Network Traffic Analysis & System Hardening

This repository documents two hands-on QIYAS cybersecurity lab modules covering **network traffic monitoring and malware packet analysis** (Week 2) and **Windows/Linux system hardening, auditing, and rootkit detection** (Week 3)[cite: 2, 16].

* **Analysts:** Abel Gulbet, Kidus Admassu, Kidus G/Michael[cite: 2, 16]
* **Hypervisor:** VMware Workstation (Host-Only Networks: `192.168.57.0/24` & `192.168.56.0/24`)[cite: 2, 16]
* **Dates Performed:** July 17–19, 2026 (Week 2) & July 28, 2026 (Week 3)[cite: 2, 16]

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `QIYAS_Lab_Report_.pdf` | **Week 2 Report:** Network discovery, traffic monitoring, session reconstruction, and IOC extraction[cite: 2] |
| `QIYAS_Lab_Report_2.pdf` | **Week 3 Report:** Windows GPO hardening, AppLocker enforcement, Linux `auditd` monitoring, and rootkit triage[cite: 16] |
| `rkhunter_report (2).txt` | Raw `rkhunter --check` output log from `ubuntu-srv`[cite: 1, 18] |
| `chkrootkit_report (2).txt` | Raw `chkrootkit` output log from `ubuntu-srv`[cite: 1, 19] |

---

## What Was Done

### Part 1: Networking & Practical Traffic Analysis (`QIYAS_Lab_Report_.pdf`)

#### Lab Environment (`192.168.57.0/24`)
* **Kali Analyst (`192.168.57.21`):** Kali GNU/Linux Rolling[cite: 2]
* **Gateway (`192.168.57.10`):** pfSense / FreeBSD 11.2-RELEASE[cite: 3]
* **Windows Target (`192.168.57.20`):** Windows 10/11 (`desktop-otinctk`)[cite: 3]
* **Linux Target (`192.168.57.30`):** Metasploitable2 (`Linux 2.6.9–2.6.33`)[cite: 3]
* **Web Target (`192.168.57.40`):** Damn Vulnerable Web Application (DVWA) Docker container[cite: 3]

#### Key Activities & Findings
* **Active Reconnaissance & Enumeration:** Ran `nmap -sV -O` across `192.168.57.0/24`[cite: 4]. Identified 22 open services on Metasploitable2—including critical exposures like a root bindshell (`1524/tcp`), backdoored `vsftpd 2.3.4` (`21/tcp`), and clear-text `Telnet` (`23/tcp`)—while confirming firewall filtering on the Kali and Windows hosts[cite: 6, 7].
* **Passive Monitoring & Dashboards:** Captured live traffic with `Zeek` (`conn.log`, `dns.log`, `notice.log`), `tcpdump`, and `ntopng` (v6.7.260715) to profile baseline protocols and top talkers[cite: 2, 4].
* **Packet Filtering & Scan Signature Analysis:** Isolated Nmap SYN scan patterns against `192.168.57.30` in Wireshark using display filters (`ip.addr == 192.168.57.30` and `tcp.flags.syn == 1 and tcp.flags.ack == 0`)[cite: 4, 6].
* **HTTP Credential & Object Extraction:** Captured unencrypted `admin/admin` login credentials over HTTP against DVWA and extracted web assets via Wireshark (`File > Export Objects > HTTP`)[cite: 4, 8].
* **Malware PCAP Forensics & IOC Extraction:** Analyzed a `2026-02-28` malware traffic capture using `NetworkMiner` and Wireshark TCP stream reconstruction[cite: 4]. Identified a compromised Windows host (`DESKTOP-TEYQ2NR` / `10.2.28.88`) communicating with external C2 server `45.131.214.85:443` via **NetSupport Manager RAT**, alongside an exposed Kerberos pre-auth hash for domain user `brolf` (`easyas123.tech`)[cite: 13].

---

### Part 2: Secure System Administration & Rootkit Detection (`QIYAS_Lab_Report_2.pdf`)

#### Lab Environment (`192.168.56.0/24`)
* **Domain Controller (`192.168.56.21`):** `dc01` (Windows Server 2019/2022)[cite: 17]
* **Windows Workstation (`192.168.56.20`):** `win10-ws` (Windows 10/11, domain-joined)[cite: 17]
* **Linux Server (`192.168.56.31`):** `ubuntu-srv` (Ubuntu Server 22.04)[cite: 17]

#### Key Activities & Findings
* **Windows GPO Hardening:** Deployed a centralized Group Policy Object from `dc01` enforcing a 14-character minimum password length, 24-password history, account lockout after 5 invalid attempts (10-minute duration/window), and SMBv1 disablement (`SMB1 = 0` verified in registry)[cite: 17, 19].
* **AppLocker Application Allow-Listing:** Configured Executable and Packaged App default allow rules on `win10-ws`, enabled the `AppIDSvc` service, and verified enforcement by blocking an unsigned executable (`wataro endo`) launched from `Downloads`[cite: 17, 19].
* **Linux File-Integrity Monitoring (`auditd`):** Configured `auditd` watch rules (`key=auth_files`) on `/etc/passwd`, `/etc/shadow`, and `/etc/ssh/sshd_config` on `ubuntu-srv`, verifying syscall/path audit capture via `ausearch`[cite: 17, 20].
* **Rootkit Scanning & False-Positive Triage (`rkhunter` & `chkrootkit`):**
  * Scanned `ubuntu-srv` with both tools; **0 known rootkits** were found[cite: 18, 19].
  * Triaged and cleared 31 `rkhunter` immutable-bit warnings on `/usr/bin` binaries after `lsattr` confirmed the underlying VM filesystem does not support extended attributes[cite: 18, 19].
  * Triaged and cleared 9 `chkrootkit` suspicious-path alerts under `/usr/lib` (confirmed as benign `.deb` debug `.build-id` directories and RubyGem metadata files) as well as promiscuous mode on `ens33` caused by `NetworkManager`[cite: 19, 21].
