# Certified Professional Penetration Tester (eCPPTv3) — Offensive Security Playbook

[![Certification](https://img.shields.io/badge/INE%20Security-eCPPT%20Certified-1E3A8A?style=for-the-badge)](https://certs.ine.com/a9fc0318-35d6-48f5-b145-0b4e71e871f6)
[![Credential ID](https://img.shields.io/badge/Credential%20ID-20190926-0F172A?style=for-the-badge)](https://certs.ine.com/a9fc0318-35d6-48f5-b145-0b4e71e871f6)
[![Hack The Box](https://img.shields.io/badge/HTB-Skilled%20(Lvl%2032)-9FEF00?style=for-the-badge&logo=hackthebox&logoColor=black)](https://github.com/710Tifa/htb-writeups)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-Top%208%25-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/tifa2031)

A structured collection of **offensive security methodologies, Active Directory attack playbooks, web exploitation workflows, and post-exploitation command references** compiled while preparing for and earning the **INE Certified Professional Penetration Tester (eCPPTv3)** certification.

---

## ⚠️ Legal & INE NDA Compliance Disclaimer

* **Authorized Use Only:** All techniques, scripts, and command references in this repository are documented strictly for **educational purposes, authorized penetration testing engagements, and legal lab environments**.
* **Strict INE NDA Compliance:** In full compliance with INE Security's Certification Candidate Agreement and Non-Disclosure Agreement (NDA), this repository contains **zero exam spoilers, flags, proprietary lab walkthroughs, or confidential exam details**.
* **Hack The Box Policy Compliance:** All practical case studies referenced in this repository cover **exclusively Retired Hack The Box machines** whose public writeups are permitted under HTB Terms of Service.

---

## 📂 Repository Structure

| Module | File | Description |
| :--- | :--- | :--- |
| **01. General Methodology** | [`playbooks/01-General-Pentest-Methodology.md`](playbooks/01-General-Pentest-Methodology.md) | End-to-end pentest workflow: Nmap recon, port-by-port enumeration (`21`–`6379`), Linux & Windows privilege escalation, shell stabilization, and reporting templates. |
| **02. Web Exploitation** | [`playbooks/02-Web-Application-Methodology.md`](playbooks/02-Web-Application-Methodology.md) | Web enumeration (`ffuf`, `gobuster`, `feroxbuster`), SQLi, XSS-to-RCE chains, LFI/RFI, Command Injection, File Upload bypasses, and SSRF exploitation. |
| **03. Active Directory** | [`playbooks/03-Active-Directory-Playbook.md`](playbooks/03-Active-Directory-Playbook.md) | Full AD kill chain: unauthenticated enum, AS-REP Roasting, Kerberoasting, BloodHound & PowerView, ACL abuse, Delegation (Unconstrained, Constrained, RBCD), ADCS (`ESC1`), DCSync, and Golden/Silver Tickets. |
| **04. Password Attacks** | [`playbooks/04-Password-Attacks-and-Cracking.md`](playbooks/04-Password-Attacks-and-Cracking.md) | Lockout-safe password spraying (`netexec`, `kerbrute`), online service auditing (`hydra`), Impacket execution (`psexec`, `wmiexec`, `smbexec`), and offline cracking (`hashcat`, `john`). |
| **05. Retired HTB Labs** | [`playbooks/05-Retired-HTB-Case-Studies.md`](playbooks/05-Retired-HTB-Case-Studies.md) | Step-by-step technical command chains and exploitation logic across 7 retired HTB machines (*Blue, Jerry, Shocker, Sau, Sea, Forest, Monteverde*) + Master Tool Index. |

---

## 🎯 Core Technical Domains Covered

1. **Information Gathering & Service Enumeration:** Full TCP/UDP port scanning, banner grabbing, SMB/RPC null sessions, LDAP anonymous binds, and DNS zone transfers.
2. **Web Application Exploitation:** Content discovery, virtual host fuzzing, SQL injection, Stored XSS session hijacking, Server-Side Request Forgery (SSRF), and OS command injection.
3. **Active Directory Enumeration & Exploitation:** Attack path mapping with BloodHound, Kerberos attacks (AS-REP Roasting, Kerberoasting, Pass-the-Ticket, Overpass-the-Hash), ACL abuse (`WriteDACL`, `GenericAll`, `ForceChangePassword`), Delegation abuse, and credential dumping (`Mimikatz`, `secretsdump`).
4. **Privilege Escalation & Lateral Movement:** Windows token impersonation (`SeImpersonatePrivilege`), service misconfigurations, Linux `sudo`/SUID/capabilities auditing (`GTFOBins`), and Pass-the-Hash movement (`evil-winrm`, `impacket`).

---

## 🛠️ Core Offensive Toolkit

* **Active Directory & Windows:** `Impacket`, `NetExec (CrackMapExec)`, `BloodHound / SharpHound`, `PowerView`, `Mimikatz`, `Rubeus`, `Certipy`, `Evil-WinRM`, `Kerbrute`, `BloodyAD`
* **Recon & Web:** `Nmap`, `ffuf`, `Gobuster`, `Feroxbuster`, `Burp Suite`, `SQLmap`, `WhatWeb`, `WPScan`, `Nikto`
* **Exploitation & Post-Ex:** `Metasploit Framework`, `msfvenom`, `SearchSploit`, `Responder`, `winPEAS / linPEAS`, `Hashcat`, `John the Ripper`

---

## 👤 Author & Profiles

* **Name:** Mostafa Essam Mostafa — Penetration Tester (eCPPT)
* **Certification Verification:** [certs.ine.com/a9fc0318-35d6-48f5-b145-0b4e71e871f6](https://certs.ine.com/a9fc0318-35d6-48f5-b145-0b4e71e871f6)
* **LinkedIn:** [linkedin.com/in/mostafa-essam-mostafa](https://www.linkedin.com/in/mostafa-essam-mostafa)
* **Hack The Box Writeups:** [github.com/710Tifa/htb-writeups](https://github.com/710Tifa/htb-writeups)
* **TryHackMe Profile:** [tryhackme.com/p/tifa2031](https://tryhackme.com/p/tifa2031)
