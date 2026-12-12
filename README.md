<div align="center">

# Shubhangi Abeynayaka

**Computer Engineering Undergraduate · Cybersecurity, SOC & Network Operations**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shubhangi-abeynayaka)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-Level_7_Adept_(40+_Rooms)-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/shubhangi.abeynayaka)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shubhangi.abeynayaka@gmail.com)

*Building SIEM detection labs, packet-capture threat investigations, web vulnerability assessments, and Python log forensics workflows.*

</div>

> [!NOTE]
> **Looking for Early 2027 Internships:** Seeking a **6-month industrial training placement** in **Cybersecurity, SOC Operations, Network Engineering, or IT Infrastructure**.

---

## Security & Networking Lab Repositories

### 1. [Wireshark Network Traffic Analysis: Case Study Series](https://github.com/shubhangi-abeynayaka/wireshark-traffic-analysis)
`Wireshark` · `TCP/IP` · `DNS` · `HTTP/TLS (SNI)` · `Kerberos` · `SAMR` · `MITRE ATT&CK`
- **[Case 01 — NetSupport Manager RAT](https://github.com/shubhangi-abeynayaka/wireshark-traffic-analysis/blob/main/case-01-netsupport-rat/README.md):** Isolated plain-text `HTTP POST` C2 beaconing running over non-standard TCP port `443` without a TLS handshake (`T1071.001`, `T1571`); extracted host and user artifacts via NetBIOS, Kerberos, and SAMR.
- **[Case 02 — Kongtuke ClickFix Infection](https://github.com/shubhangi-abeynayaka/wireshark-traffic-analysis/blob/main/case-02-kongtuke-clickfix/README.md):** Investigated an Active Directory compromise over encrypted HTTPS by inspecting TLS `Client Hello` (SNI) handshakes to map the ClickFix lure domain (`.cfd`), staging hosts, and rotating C2 beacons (`T1204`, `T1105`, `T1071.001`), attributing the infection via Kerberos, Windows Browser Protocol, and SAMR.

### 2. [Hybrid Wazuh SOC Lab: SIEM Detection & Automated Response](https://github.com/shubhangi-abeynayaka/hybrid-wazuh-siem-lab)
`Wazuh SIEM` · `Ubuntu Linux` · `Windows 11` · `iptables` · `VirtualBox NAT` · `MITRE ATT&CK`
- Deployed a two-node SIEM architecture (Ubuntu Wazuh Manager + Windows 11 endpoint agent) with real-time File Integrity Monitoring (FIM) and **[custom XML correlation rules](https://github.com/shubhangi-abeynayaka/hybrid-wazuh-siem-lab/blob/main/rules/local_rules.xml)** for SSH brute-force attempts (`T1110`) and Windows `Guest` account activation (Event ID `4722` / `T1078`).
- Configured automated `iptables` `firewall-drop` active response and resolved a VirtualBox NAT gateway (`10.0.2.2`) self-lockout using a 60-second recovery timeout and allowlisting controls.

### 3. [Web Application Vulnerability Assessment & Apache Log Forensics](https://github.com/shubhangi-abeynayaka/web-vuln-assessment-log-forensics)
`Python` · `DVWA` · `PHP` · `MySQL` · `Apache Logs` · `OWASP Top 10`
- Exploited SQL Injection, Reflected XSS, and OS Command Injection in a local DVWA lab and documented code-level fixes (PDO prepared statements, `htmlspecialchars()`, and IPv4 octet allowlisting).
- Built a Python CLI forensic analyzer with SHA-256 chain-of-custody hashing, URL-decoded regex detection, and HTTP response-size anomaly checks across 125 log events, exporting structured incident reports and JSON IOCs.

---

## Core Stack & Lab Focus

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-00A9E0?style=for-the-badge)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows_11-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

- **Active Practice:** Offensive & defensive labs on TryHackMe (40+ rooms covering Linux, Windows Fundamentals, Cryptography, Log Analysis, SIEM, and SOC phishing simulations).
- **Network Engineering:** Multi-VLAN OSPF routing, subnetting, DHCP/DNS, and NAT/port-forwarding topologies built in Cisco Packet Tracer and VirtualBox.

---

## Certifications & Project Recognition

[![Linux Essentials](https://img.shields.io/badge/Cisco-Linux_Essentials-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)](https://www.credly.com/badges/ddb21454-5dd7-463c-ad64-26c092eb6725/public_url)
[![Python Essentials 1](https://img.shields.io/badge/Cisco-Python_Essentials_1-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)](https://www.credly.com/badges/8a3b763d-0732-4761-9a0d-cf3a531fa1b1/public_url)
[![Intro to SQL](https://img.shields.io/badge/Kaggle-Intro_to_SQL-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/learn/certification/shubhangiabeynayaka/intro-to-sql)

- **TechThrive 2026 (Exhibition & Competition):** 2nd Runner-Up (out of 6 finalist teams) presenting **[OrbitCare](https://github.com/shubhangi-abeynayaka/dementia-caregiver-app)** — a low-cost LoRa wearable location tracker with edge geofencing and MQTT telemetry.
