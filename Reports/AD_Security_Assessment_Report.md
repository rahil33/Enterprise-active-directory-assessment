# Active Directory Security Assessment Report

## Executive Summary

This project presents a structured security assessment of an enterprise-style Active Directory environment deployed within an isolated virtual laboratory. The assessment focused on infrastructure deployment, authenticated enumeration, privilege relationship analysis, and professional documentation using industry-standard security tools.

The objective was to understand how an internal security assessment is performed against an Active Directory environment while documenting the engagement using a methodology similar to professional cybersecurity consulting reports.

---

# Assessment Objectives

The assessment was designed to achieve the following objectives:

* Deploy a functional Windows Server 2022 Active Directory environment.
* Configure an enterprise domain (SECURITYLAB.LOCAL).
* Validate network connectivity between the attacker workstation and the Domain Controller.
* Perform authenticated Active Directory enumeration.
* Analyze privilege relationships using BloodHound Community Edition.
* Produce professional security documentation and recommendations.

---

# Environment

| Component         | Details                      |
| ----------------- | ---------------------------- |
| Host OS           | Windows 11                   |
| Hypervisor        | Oracle VirtualBox            |
| Domain Controller | Windows Server 2022          |
| Domain            | SECURITYLAB.LOCAL            |
| Attacker Machine  | Kali Linux Rolling           |
| Graph Database    | Neo4j                        |
| Graph Analysis    | BloodHound Community Edition |

---

# Assessment Methodology

The engagement followed a structured assessment process:

1. Lab Deployment
2. Network Verification
3. Network Service Enumeration
4. SMB Enumeration
5. LDAP Enumeration
6. BloodHound Data Collection
7. Privilege Relationship Analysis
8. Risk Assessment
9. Security Recommendations

---

# Activities Performed

The following assessment activities were completed successfully:

* Active Directory deployment
* Organizational Unit configuration
* User and Group administration
* Network verification
* Nmap service enumeration
* SMB authentication
* LDAP enumeration
* BloodHound data collection
* Neo4j graph analysis
* Administrative relationship review

---

# Assessment Findings

## Finding 1

**Active Directory infrastructure successfully deployed**

The domain controller was configured successfully and Active Directory services were operational.

**Severity:** Informational

---

## Finding 2

**Enterprise services identified**

Enumeration confirmed the presence of expected enterprise services including DNS, Kerberos, LDAP, SMB, RPC, and RDP.

**Severity:** Informational

---

## Finding 3

**Administrative relationships successfully visualized**

BloodHound graph analysis successfully identified users, groups, computers, Organizational Units, and privileged administrative relationships.

**Severity:** Informational

---

## Finding 4

**Authenticated enumeration completed**

Authenticated SMB and LDAP enumeration demonstrated how an authorized user can collect valuable directory information during an internal assessment.

**Severity:** Low

---

# Risk Summary

| Area                         | Risk          |
| ---------------------------- | ------------- |
| Network Services             | Informational |
| Active Directory Enumeration | Low           |
| Administrative Groups        | Medium        |
| Privileged Relationships     | Medium        |

---

# Recommendations

The following security improvements are recommended for enterprise Active Directory environments:

* Apply the Principle of Least Privilege.
* Reduce Domain Admin membership.
* Deploy Microsoft LAPS.
* Enable Multi-Factor Authentication.
* Monitor privileged group modifications.
* Enable Advanced Security Auditing.
* Review Organizational Unit permissions regularly.
* Conduct periodic Active Directory security assessments.

---

# Skills Demonstrated

* Active Directory Administration
* Windows Server Management
* Virtual Lab Deployment
* Network Enumeration
* SMB Enumeration
* LDAP Enumeration
* BloodHound Analysis
* Neo4j Integration
* Technical Documentation
* Enterprise Security Assessment

---

# Conclusion

This assessment successfully demonstrated the deployment and evaluation of an enterprise Active Directory environment using industry-standard tools. The project provided practical experience in Active Directory administration, network enumeration, graph-based privilege analysis, and professional security reporting while maintaining a non-destructive assessment methodology within a controlled laboratory environment.
