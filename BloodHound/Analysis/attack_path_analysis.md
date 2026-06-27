# Attack Path Analysis

## Objective

BloodHound provides graph-based visualization of potential privilege paths within an Active Directory environment.

The purpose of this analysis was to understand administrative relationships rather than perform exploitation.

---

## Analysis Performed

The assessment reviewed:

* User memberships
* Administrative groups
* Domain relationships
* Computer containers
* Object permissions

Graph exploration demonstrated how BloodHound can identify privileged paths across enterprise environments.

---

## Observations

The configured Administrator account maintains direct membership within Domain Admins.

This relationship reflects the intended design of the laboratory and provides a simple example of privilege inheritance.

No exploitation techniques or attack simulations were conducted during this assessment.

---

## Assessment Scope

This project focused exclusively on:

* Enumeration
* Relationship mapping
* Graph analysis
* Documentation

Credential attacks, lateral movement, privilege escalation, and persistence techniques were intentionally excluded.

---

## Conclusion

BloodHound effectively illustrated privilege relationships and administrative structure within the lab, demonstrating its value as both a security assessment and defensive auditing tool.
