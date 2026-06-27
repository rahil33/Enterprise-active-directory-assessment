# Tools Used

## Overview

This assessment utilized industry-standard tools commonly used during Active Directory security assessments, internal penetration tests, and enterprise network reconnaissance.

---

# Oracle VirtualBox

**Purpose**

Oracle VirtualBox was used to deploy an isolated enterprise laboratory environment consisting of a Windows Server 2022 Domain Controller and a Kali Linux attacker workstation.

---

# Windows Server 2022

**Purpose**

Windows Server 2022 was configured as the Active Directory Domain Controller for the SECURITYLAB.LOCAL environment.

**Role**

* Domain Controller
* DNS Server
* Active Directory Domain Services
* Authentication Server

---

# Kali Linux

**Purpose**

Kali Linux served as the offensive security workstation used for reconnaissance, enumeration, and BloodHound data collection.

---

# Nmap

**Purpose**

Network reconnaissance and service discovery.

**Used For**

* Host discovery
* TCP port scanning
* Service identification
* Active Directory service validation

---

# NetExec

**Purpose**

Authenticated SMB enumeration.

**Used For**

* SMB authentication
* Share enumeration
* Domain identification
* Server information gathering

---

# BloodHound Community Edition

**Purpose**

Graph-based Active Directory relationship analysis.

**Used For**

* Privilege mapping
* User relationship analysis
* Administrative group visualization
* Attack path analysis

---

# BloodHound.py

**Purpose**

Active Directory data collection.

**Collected Objects**

* Users
* Groups
* Computers
* ACLs
* Organizational Units
* Administrative relationships

---

# Neo4j

**Purpose**

Graph database backend for BloodHound Community Edition.

**Role**

* Relationship storage
* Graph queries
* Object visualization

---

# Windows Command Prompt

Used for:

* Network configuration
* Domain verification
* Hostname validation
* Administrative commands

---

# Linux Terminal

Used for:

* Enumeration
* BloodHound collection
* File management
* Project organization
* Git version control

---

# Skills Demonstrated

The following technical competencies were developed through this project:

* Active Directory Administration
* Windows Server Deployment
* Network Enumeration
* SMB Enumeration
* LDAP Enumeration
* BloodHound Analysis
* Neo4j Integration
* Virtual Lab Deployment
* Security Documentation
* Git Version Control
