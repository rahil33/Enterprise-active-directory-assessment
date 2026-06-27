# Privilege Relationships

## Objective

One of the primary objectives of BloodHound is to visualize privilege relationships that may not be immediately apparent through manual enumeration.

This assessment focused on identifying administrative memberships and delegated permissions within the SECURITYLAB.LOCAL environment.

---

## Administrative Membership

Analysis confirmed that the built-in Administrator account maintains membership within privileged Active Directory groups including:

* Domain Admins
* Enterprise Admins
* Administrators

These relationships were clearly represented within the BloodHound graph database.

---

## Graph Relationships

BloodHound identified several relationship types including:

* MemberOf
* GenericAll
* WriteOwner
* WriteDacl
* Owns

These permissions describe how privileged objects interact with one another and are valuable during security reviews.

---

## Assessment

Within this controlled laboratory environment, administrative relationships matched the intended Active Directory configuration.

No unexpected privilege delegations were identified during the assessment.

---

## Conclusion

Privilege relationship visualization confirmed that BloodHound successfully represented administrative memberships and object permissions across the domain.
