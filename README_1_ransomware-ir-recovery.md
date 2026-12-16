# Ransomware Incident Response & Recovery Plan

**Type:** Academic case study, Incident Response and Investigation (B.S. Cybersecurity, SNHU)
**Focus:** Incident response lifecycle, containment, business continuity, disaster recovery
**Frameworks:** NIST incident response lifecycle, CIS Critical Security Controls v8.1, CISA #StopRansomware Guide

---

## Scenario

A Finance employee reports a ransom message on their workstation, and critical financial files can no longer be opened. The help desk technician who receives the report is unsure what to do. During the investigation, two more problems come to light:

- The **network segmentation** between departments was planned but **never implemented**, so the whole organization shares one flat network.
- The only backups are **monthly copies stored locally**, which may be reachable from the infected environment.

My task was to manage the incident, keep Finance operating, and recommend how the organization should recover and prevent a repeat.

---

## 1. Scoping the Incident: Affected Assets

| Asset | Status | Why it matters |
|---|---|---|
| Finance workstation | Confirmed compromised | Patient zero; shows the ransom note |
| Critical financial files | Encrypted / inaccessible | Needed for daily financial operations |
| Shared drives and servers | At risk | Reachable because segmentation was never in place |
| Workstations in other departments | At risk | Same flat network |
| Local monthly backups | At risk | If encrypted, recovery options disappear |

---

## 2. Containment

1. **Isolate the infected host.** Disconnect the Finance workstation from the network right away.
2. **Trace lateral movement.** Identify which endpoints, shares and servers the workstation talked to, and quarantine any that show signs of compromise.
3. **Segment on the fly.** Use switches, VLANs and firewall rules to restrict traffic between affected and exposed areas, since the planned segmentation didn't exist.
4. **Cut off spread paths.** Block suspicious connections and temporarily disable affected network shares.
5. **Review alerts.** Check firewall and IDS alerts for unusual traffic, connections to suspicious addresses, and attempts to reach other systems.
6. **Preserve evidence.** Collect system, firewall and network logs to reconstruct the ransomware's path and the full scope.
7. **Protect the backups.** Immediately isolate the local backups from the affected environment so they stay usable for recovery.

---

## 3. Eradication & Remediation

- Clean and scan infected systems before they return to the network. **Rebuild from a trusted image** any system that can't be verified as clean.
- Patch the vulnerability used for initial access and **reset compromised credentials**.
- Properly **segment the departments** that were never separated.
- **Recover Finance data:** restore from the most recent clean, pre-infection backup after verifying its integrity. If no clean backup exists, identify the ransomware family and check trusted sources for a public decryptor **instead of paying the ransom**.
- Keep **EDR, SIEM and network monitoring** active after restoration to catch reinfection before the incident is closed.
- Run a **lessons-learned review** and give help desk staff clear ransomware procedures and training.

---

## 4. Business Continuity: Keeping Finance Running

- Move Finance's critical work to a **clean, isolated Disaster Recovery as a Service (DRaaS) environment**.
- Restore only the **minimum resources** needed for critical financial work (applications, accounts, data, supporting services) instead of everything at once.
- Use **RTO and RPO** to set how fast Finance must resume and how much data may need to be rebuilt.
- After the production network is cleaned and confirmed safe, **fail back** and transfer the work completed during the outage.

---

## 5. Disaster Recovery Recommendations

### Failover
- Replicate critical Finance workloads to an isolated DRaaS environment using frequent snapshots.
- Security staff must **confirm the recovery point is clean** before approving the switch.
- **People:** Finance staff need instructions and possibly training for the temporary environment.
- **Process:** the DR plan defines when failover happens, which services are restored first, and when failback is safe.
- **Technology:** the recovery environment has strong access controls and monitoring so ransomware can't spread into it.

### Updated Backup Strategy

| Before | After |
|---|---|
| One monthly backup | Daily incremental + weekly full backups |
| Stored locally, reachable from the network | **3-2-1 rule:** 3 copies, 2 media types, 1 off-site |
| Never tested | Restores tested regularly for availability and integrity |
| Can be encrypted by ransomware | At least one **immutable or offline** copy |

---

## 6. Prevention

| Control | How it helps in this scenario |
|---|---|
| **CIS Control 1:** Inventory of enterprise assets | Would have revealed that departments were still connected |
| **CIS Control 2:** Inventory of software assets | Identifies unauthorized or vulnerable software |
| System hardening | Patching, removing unused services and ports, secure configurations |
| MFA + least privilege | Limits what a compromised account can reach |
| IDS + EDR | Earlier warning instead of waiting for an employee to report locked files |
| Tabletop exercises | Fixes the help desk's uncertainty about what to do |
| Security awareness training | Realistic phishing examples so users recognize and report threats |

---

## Skills Demonstrated

`Incident Response` `Ransomware Containment` `Network Segmentation` `Evidence Preservation` `Business Continuity` `Disaster Recovery` `DRaaS / Failover` `Backup Strategy (3-2-1, Immutable)` `RTO / RPO` `CIS Controls` `EDR / SIEM / IDS`

---

## References

- CISA. *#StopRansomware Guide.* https://www.cisa.gov/stopransomware/ransomware-guide
- Center for Internet Security. *CIS Control 1: Inventory and Control of Enterprise Assets.* https://www.cisecurity.org/controls/inventory-and-control-of-enterprise-assets
- Center for Internet Security. *CIS Control 2: Inventory and Control of Software Assets.* https://www.cisecurity.org/controls/inventory-and-control-of-software-assets
- Smalley, I., & Flinders, M. *What is disaster recovery as a service (DRaaS)?* IBM. https://www.ibm.com/think/topics/draas
- Heindl-Schober, A. (2026). *3-2-1 backup rule explained.* HYCU. https://www.hycu.com/blog/3-2-1-backup-rule-explained-how-it-works-why-it-matters
