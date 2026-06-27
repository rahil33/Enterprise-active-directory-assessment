# Domain Overview

## Overview

BloodHound Community Edition was used to visualize the Active Directory relationships collected from the SECURITYLAB.LOCAL domain. The imported dataset provided visibility into users, groups, computers, containers, Organizational Units (OUs), and administrative relationships.

The objective of this analysis was to understand the logical structure of the domain and identify privileged objects that may represent valuable attack targets during an internal security assessment.

---

## Domain Information

| Property          | Value                        |
| ----------------- | ---------------------------- |
| Domain            | SECURITYLAB.LOCAL            |
| Functional Level  | Windows Server 2016          |
| Domain Controller | DC01                         |
| Analysis Platform | BloodHound Community Edition |

---

## Observed Objects

The collected dataset contained multiple Active Directory object types including:

* Users
* Security Groups
* Organizational Units
* Domain Controllers
* Computers
* Administrative Containers

These objects formed the foundation for privilege relationship analysis.

---

## Key Observations

The environment demonstrates a typical enterprise Active Directory hierarchy consisting of administrative groups, user accounts, and Organizational Units.

BloodHound successfully mapped relationships between these objects, enabling visualization of administrative permissions and delegated control throughout the domain.

---

## Conclusion

The domain topology was successfully imported into BloodHound and served as the baseline for subsequent privilege analysis and security assessment.
