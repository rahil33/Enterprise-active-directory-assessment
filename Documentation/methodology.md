# Methodology

## Assessment Overview

The assessment followed a structured internal penetration testing methodology designed to evaluate the security posture of a Windows Active Directory environment. All testing activities were performed within an isolated virtual lab to simulate an enterprise domain infrastructure while maintaining a controlled environment.

The objective of the assessment was to identify exposed services, enumerate Active Directory objects, analyze privilege relationships, and evaluate potential attack paths available to an authenticated attacker.

---

## Assessment Workflow

The engagement was conducted in multiple phases, beginning with infrastructure deployment and ending with attack path analysis and security recommendations.

```text
Lab Deployment
        │
        ▼
Network Verification
        │
        ▼
Host Discovery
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
Domain Enumeration
        │
        ▼
BloodHound Data Collection
        │
        ▼
Privilege Relationship Analysis
        │
        ▼
Risk Assessment
        │
        ▼
Security Recommendations
```

---

## Phase 1 – Lab Deployment

A virtual enterprise environment was deployed using Oracle VirtualBox. The infrastructure consisted of a Windows Server 2022 Domain Controller and a Kali Linux attacker workstation connected through an isolated Host-Only virtual network.

The domain **SECURITYLAB.LOCAL** was configured with Organizational Units, users, groups, and administrative accounts to emulate a small enterprise Active Directory deployment.

---

## Phase 2 – Network Verification

Prior to security testing, connectivity between the attacker workstation and the Domain Controller was verified.

Verification activities included:

* IP address validation
* Host connectivity testing
* DNS resolution verification
* Network configuration review

This ensured that subsequent enumeration activities were performed against a reachable target.

---

## Phase 3 – Network Enumeration

Initial reconnaissance focused on identifying exposed network services.

Nmap was used to enumerate open TCP ports and identify Active Directory related services including:

* DNS (53)
* Kerberos (88)
* RPC (135)
* LDAP (389)
* SMB (445)
* RDP (3389)

Service fingerprinting confirmed the target as a Windows Server 2022 Domain Controller.

---

## Phase 4 – SMB Enumeration

SMB enumeration was performed using NetExec to validate domain authentication and identify accessible resources.

The assessment included:

* SMB protocol identification
* Domain validation
* Share enumeration
* Authentication testing
* User discovery

These activities provided an understanding of the services available to authenticated users.

---

## Phase 5 – LDAP Enumeration

LDAP enumeration was conducted to identify information exposed through Active Directory.

Collected information included:

* Domain naming context
* Organizational structure
* Users
* Groups
* Directory objects

The collected information was later correlated with BloodHound analysis.

---

## Phase 6 – BloodHound Collection

BloodHound.py was used to collect Active Directory relationship data.

Collection included:

* Users
* Groups
* Computers
* ACLs
* Organizational Units
* Group memberships
* Administrative relationships

The resulting dataset was imported into BloodHound Community Edition for visualization and analysis.

---

## Phase 7 – Privilege Analysis

BloodHound graphs were analyzed to identify privileged objects and administrative relationships within the domain.

Analysis focused on:

* Domain Administrators
* Enterprise Administrators
* Administrative group membership
* Privileged object relationships
* Potential attack paths

No exploitation was performed during this assessment.

---

## Phase 8 – Risk Evaluation

The collected information was reviewed to determine the potential security impact of identified configurations.

Findings were categorized according to:

* Exposure
* Privilege level
* Administrative access
* Potential attack surface
* Recommended mitigation strategies

---

## Assessment Limitations

The assessment was intentionally limited to reconnaissance, enumeration, and privilege relationship analysis within the laboratory environment.

The following activities were intentionally excluded:

* Credential attacks
* Password spraying
* Kerberoasting
* Pass-the-Hash
* Remote code execution
* Lateral movement
* Persistence techniques

This approach ensured that the assessment remained focused on defensive evaluation and documentation while preserving the integrity of the lab environment.

---

## Outcome

The assessment successfully demonstrated a complete Active Directory security review including network enumeration, SMB and LDAP analysis, BloodHound relationship mapping, and security documentation. The resulting evidence provides a structured view of the domain architecture and serves as the foundation for subsequent findings, risk assessment, and security hardening recommendations.
