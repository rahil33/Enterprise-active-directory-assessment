# Enterprise Active Directory Security Assessment

> **A comprehensive Active Directory security assessment laboratory demonstrating enterprise domain deployment, network enumeration, BloodHound relationship analysis, and professional security reporting.**

---

# Project Overview

This project demonstrates the deployment, enumeration, analysis, and documentation of an enterprise-style Active Directory environment built within an isolated virtual laboratory.

The objective was to simulate a realistic Windows enterprise network and perform an internal Active Directory security assessment using industry-standard offensive security tools while documenting the engagement in the style of a professional security consultancy.

Unlike many Active Directory walkthroughs, this repository focuses not only on technical execution but also on structured documentation, methodology, reporting, and defensive recommendations.

---

# Objectives

* Deploy a Windows Server 2022 Domain Controller
* Configure an enterprise Active Directory domain
* Build an isolated penetration testing laboratory
* Perform network and service enumeration
* Enumerate SMB and LDAP services
* Collect BloodHound relationship data
* Analyze privileged Active Directory objects
* Produce professional security documentation
* Recommend enterprise security improvements

---

# Lab Architecture

```text
                    Host Windows 11
                           │
        ┌──────────────────┴──────────────────┐
        │                                     │
        ▼                                     ▼
  Kali Linux                           Windows Server 2022
 (Attacker VM)                           Domain Controller
        │                                     │
        └──────────── Host-Only Network ──────┘
                           │
                    SECURITYLAB.LOCAL
                           │
                     Active Directory
                           │
             BloodHound Community Edition
                           │
                         Neo4j
```

---

# Technologies

| Category          | Technology          |
| ----------------- | ------------------- |
| Hypervisor        | Oracle VirtualBox   |
| Domain Controller | Windows Server 2022 |
| Attacker Machine  | Kali Linux          |
| Active Directory  | AD DS               |
| Graph Database    | Neo4j               |
| Graph Analysis    | BloodHound CE       |
| Network Scanner   | Nmap                |
| SMB Enumeration   | NetExec             |
| Data Collection   | BloodHound.py       |

---

# Skills Demonstrated

* Active Directory Administration
* Windows Server Deployment
* Network Enumeration
* SMB Enumeration
* LDAP Enumeration
* BloodHound Analysis
* Neo4j Graph Analysis
* Active Directory Security Assessment
* Technical Documentation
* Enterprise Reporting

---

# Repository Structure

```text
Enterprise-Active-Directory-Security-Assessment/

├── BloodHound/
│   ├── Analysis/
│   └── Data/
│
├── Documentation/
│
├── Enumeration/
│
├── Evidence/
│
├── Reports/
│
├── Screenshots/
│
├── Tools/
│
├── README.md
└── LICENSE
```

---

# Assessment Workflow

```text
Environment Deployment
        │
        ▼
Network Verification
        │
        ▼
Service Enumeration
        │
        ▼
SMB Enumeration
        │
        ▼
LDAP Enumeration
        │
        ▼
BloodHound Collection
        │
        ▼
Privilege Analysis
        │
        ▼
Risk Assessment
        │
        ▼
Security Recommendations
```

---

# Assessment Scope

## Included

* Active Directory deployment
* Network verification
* Service discovery
* SMB enumeration
* LDAP enumeration
* BloodHound analysis
* Neo4j integration
* Administrative relationship analysis
* Security documentation
* Risk assessment

## Excluded

* Password spraying
* Kerberoasting
* AS-REP Roasting
* Pass-the-Hash
* Remote Code Execution
* Malware deployment
* Persistence
* Lateral movement

This project intentionally focuses on reconnaissance, analysis, and documentation within a controlled environment.

---

# Tools Used

* Oracle VirtualBox
* Windows Server 2022
* Kali Linux
* Active Directory Domain Services
* Neo4j
* BloodHound Community Edition
* BloodHound.py
* Nmap
* NetExec
* Windows Command Prompt
* Linux Terminal

---

# Key Features

* Enterprise Active Directory deployment
* Windows Server 2022 Domain Controller
* Host-only penetration testing lab
* BloodHound graph visualization
* Neo4j database integration
* SMB authentication analysis
* LDAP enumeration
* Professional assessment documentation
* MITRE ATT&CK mapping
* Security hardening recommendations

---

# Screenshots

The repository includes screenshots covering every stage of the assessment including:

* Domain Controller configuration
* Active Directory setup
* Organizational Units
* Network verification
* Nmap enumeration
* SMB authentication
* Neo4j configuration
* BloodHound collection
* Domain overview
* Administrative group analysis
* Pathfinding
* Graph analysis

---

# Learning Outcomes

This project strengthened practical experience in:

* Active Directory deployment
* Enterprise Windows administration
* Internal penetration testing methodology
* Network reconnaissance
* SMB and LDAP enumeration
* Graph-based privilege analysis
* Technical reporting
* Security documentation

---

# Future Improvements

Planned enhancements include:

* Multi-Domain Forest
* Windows 11 Enterprise Workstations
* Kerberos Security Assessment
* Active Directory Certificate Services (AD CS)
* Microsoft Defender Integration
* Sysmon Deployment
* SIEM Integration
* Sigma Detection Rules
* Purple Team Detection Engineering

---

# Disclaimer

This project was conducted exclusively within a self-hosted virtual laboratory for educational purposes.

All systems were personally deployed and owned by the author.

No unauthorized testing or assessment was performed against production or third-party infrastructure.

---

# Author

**Mohammed Rahil**

Cybersecurity Student | Offensive Security | Active Directory | Enterprise Security

This repository demonstrates practical experience in Active Directory assessment, enterprise security documentation, and graph-based privilege analysis using industry-standard tools.
