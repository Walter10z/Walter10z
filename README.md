# Hi, I'm Walter 👋

I build hands-on cybersecurity labs focused on **SOC operations**, **cloud security**, and **vulnerability management**. Each project below includes the setup, the attack or scan, what the logs showed, and how I fixed or detected it.

## 🛡️ Projects

### [Azure SOC + Honeynet](https://github.com/Walter10z/Azure-SOC-Honeynet)
Built a honeynet in Azure, exposed it to live internet traffic, and monitored it with Microsoft Sentinel. After I hardened the network, Sentinel incidents dropped from **236 to 0** and malicious inbound flows from **70,163 to 0**.

*Azure, Microsoft Sentinel, Log Analytics, NSGs, Private Endpoints*

### [Active Directory Home Lab: Attacking and Detecting with Splunk](https://github.com/Walter10z/Active-Directory)
Built an Active Directory domain, brute-forced a domain user over RDP from Kali Linux, and traced the attack in Splunk through Windows logon events. Also simulated MITRE ATT&CK techniques with Atomic Red Team.

*Active Directory, Splunk, Sysmon, Kali Linux, Crowbar, Atomic Red Team*

### [Vulnerability Management with Nessus](https://github.com/Walter10z/Vulnerability-Scanner-Nessus)
Scanned an outdated Windows 10 VM with and without credentials. The unauthenticated scan found only **18 informational** items; the credentialed scan found **225 critical, high, and medium vulnerabilities**. I then remediated and rescanned to validate the fixes.

*Tenable Nessus, Azure, Windows patch management*

### [Malware Analysis Lab on AWS](https://github.com/Walter10z/Malware-Analysis-on-AWS) *(in progress)*
Planned project: an isolated AWS lab for static and dynamic malware analysis, with IOC extraction, MITRE ATT&CK mapping, YARA rules, and an optional local AI assistant.

*AWS, REMnux, FLARE-VM, Sysmon, YARA*

## 🧰 Skills and Tools

| Area | Tools |
|---|---|
| SIEM and log analysis | Microsoft Sentinel, Splunk, Log Analytics, KQL, SPL |
| Cloud | Microsoft Azure, AWS |
| Vulnerability management | Tenable Nessus |
| Endpoint and identity | Active Directory, Sysmon, Windows event logs |
| Offensive and testing | Kali Linux, Crowbar, Atomic Red Team |
| Frameworks | MITRE ATT&CK |

## 🤝 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Walter%20Mejia-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/walter-mejia-a512a7191)
