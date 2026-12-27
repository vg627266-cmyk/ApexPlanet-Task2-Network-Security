# Task 2: Network Security & Scanning | ApexPlanet Cybersecurity Internship

## Overview
This repository contains the documentation, scan results, packet analysis summary, and firewall configuration completed as part of **Task 2** of the **ApexPlanet Cybersecurity Internship**.

- **Environment:** VirtualBox (Host-Only Adapter)
- **Attacker Machine:** Kali Linux (`192.168.56.102`)
- **Target Machine:** Metasploitable2 (`192.168.56.101`)

## Key Steps Completed
1. **Network Validation & Active Reconnaissance**
   - Verified connectivity using `ping -c 4 192.168.56.101` (0% packet loss).
   - Discovered live hosts on the subnet via Nmap Ping Sweep (`nmap -sn 192.168.56.0/24`).
   - Performed banner grabbing on port 21 using Netcat (`nc -nv 192.168.56.101 21`), identifying `vsFTPd 2.3.4`.

2. **Port & Service Enumeration (Nmap)**
   - **TCP SYN, Version & OS Scan:** `sudo nmap -sS -sV -O 192.168.56.101 -oN nmap_tcp_scan.txt`
   - **UDP Scan (Top 20 Ports):** `sudo nmap -sU --top-ports 20 192.168.56.101 -oN nmap_udp_scan.txt`

3. **Vulnerability Assessment**
   - Ran Nmap NSE vulnerability scan (`sudo nmap --script vuln 192.168.56.101 -oN nmap_vuln_scan.txt`).
   - Key vulnerabilities identified:
     - **Port 21 (FTP):** `vsFTPd 2.3.4 Backdoor` (`CVE-2011-2523`)
     - **Port 25 / 5432:** `SSL POODLE` (`CVE-2014-3566`), `Logjam` (`CVE-2015-4000`), `CCS Injection` (`CVE-2014-0224`)
     - **Port 80 (HTTP):** Potential CSRF on DVWA & TWiki; exposed `/phpMyAdmin/` and `/phpinfo.php`
     - **Port 1099 (Java RMI):** Default configuration remote code execution vulnerability
     - **Port 6667 (IRC):** `UnrealIRCd` backdoor

4. **Packet Analysis (Wireshark)**
   - Captured FTP login traffic on `eth0` and saved as `ftp_capture.pcapng`.
   - Filtered using `ftp` and extracted plaintext credentials (`USER msfadmin` / `PASS msfadmin`), demonstrating the risk of unencrypted protocols.

5. **Firewall Configuration (`iptables`)**
   - Inspected default rules with `sudo iptables -L`.
   - Blocked incoming FTP traffic on port 21: `sudo iptables -A INPUT -p tcp --dport 21 -j DROP`
   - Verified and saved the ruleset: `sudo iptables -L -n | tee iptables_rules.txt`

## Tools Used
- Kali Linux, Metasploitable2, VirtualBox, Nmap, Netcat, Wireshark, iptables
