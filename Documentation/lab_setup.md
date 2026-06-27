# Lab Setup

## Overview

This project demonstrates the deployment and assessment of a controlled enterprise Active Directory environment for security testing and attack surface analysis. The objective was to simulate a realistic Windows domain infrastructure, perform enumeration using common offensive security tools, visualize privilege relationships, and document findings in a professional security assessment format.

The lab was built entirely within a virtualized environment and isolated from production systems.

---

## Lab Objectives

* Deploy a functional Active Directory domain.
* Configure a Windows Server 2022 Domain Controller.
* Connect a Kali Linux attack workstation.
* Perform network and service enumeration.
* Enumerate Active Directory objects.
* Collect BloodHound data for privilege analysis.
* Analyze administrative relationships and attack paths.
* Produce a structured security assessment report.

---

## Virtual Environment

| Component                  | Configuration       |
| -------------------------- | ------------------- |
| Hypervisor                 | Oracle VirtualBox   |
| Host Operating System      | Windows 11          |
| Domain Controller          | Windows Server 2022 |
| Attacker Machine           | Kali Linux Rolling  |
| Domain                     | SECURITYLAB.LOCAL   |
| Domain Controller Hostname | DC01                |

---

## Network Configuration

The environment uses a Host-Only virtual network to isolate communication between the attacker workstation and the Active Directory domain.

| Device            | IP Address     |
| ----------------- | -------------- |
| Kali Linux        | 192.168.56.104 |
| Domain Controller | 192.168.56.20  |

Connectivity between both systems was verified before beginning enumeration activities.

---

## Software and Tools

The following tools were used throughout the assessment.

* Nmap
* NetExec (SMB)
* BloodHound Community Edition
* BloodHound.py
* Neo4j
* Windows Active Directory Users and Computers
* Windows Command Prompt
* Linux Terminal

---

## Active Directory Structure

The lab domain contains a basic enterprise hierarchy consisting of:

* Employees Organizational Unit
* IT Department Organizational Unit
* Service Accounts Organizational Unit
* Domain Users
* Domain Administrators
* Enterprise Administrators

These objects provide sufficient complexity for Active Directory enumeration and privilege relationship analysis.

---

## Assessment Scope

The assessment focused on:

* Network discovery
* Active Directory enumeration
* SMB service enumeration
* LDAP information gathering
* BloodHound data collection
* Privilege relationship analysis
* Security hardening recommendations

No destructive actions or privilege escalation techniques were performed against the environment.

---

## Deliverables

The repository contains:

* Enumeration results
* BloodHound collection data
* Security assessment documentation
* Screenshots of each assessment phase
* Professional reporting artifacts
* Security recommendations
