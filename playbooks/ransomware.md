# Playbook: Ransomware

**Default Severity:** Sev1 (Critical) unless confirmed contained to a single non-critical endpoint with no lateral movement.
**Incident Commander required:** Yes, immediately upon confirmation.

## 1. Triggers / Indicators

- Ransom note files appearing on multiple systems or shares
- Mass file renames/extensions changes, spike in file-modification rate (detected via EDR or file-integrity monitoring)
- Shadow copy / backup deletion commands (`vssadmin delete shadows`, `wbadmin delete catalog`)
- EDR alerts for known ransomware families or encryption-behavior heuristics
- Helpdesk reports of inaccessible files across multiple users

## 2. Detection & Analysis

1. Do **not** power off affected machines unless directed (may destroy in-memory decryption keys or forensic evidence) — isolate from network instead.
2. Identify patient zero and initial access vector (phishing, RDP brute force, exploited public-facing service, supply chain).
3. Determine scope: which hosts, shares, and backup systems are affected. Check backup integrity immediately.
4. Identify the ransomware family/variant if possible (ransom note, extension, sample) — check against known decryptor availability (e.g., No More Ransom project).
5. Determine whether data was exfiltrated prior to encryption (double-extortion) — review egress logs, DLP alerts, cloud storage/API logs for the days preceding detonation.
6. Assign Incident Commander; escalate per Section 8 of the parent protocol (CISO, Executive Leadership, Legal — immediate).

## 3. Containment

**Short-term (minutes):**
- Isolate affected endpoints from the network via EDR (keep powered on).
- Disable compromised accounts and any newly created/elevated accounts used by the attacker.
- Block identified C2/IOCs at firewall, proxy, and DNS layer.
- Segment or disconnect backup infrastructure from the production network if not already isolated, to protect remaining backups.
- Force password reset + session/token revocation for all privileged and domain admin accounts if domain-level compromise is suspected.

**Long-term:**
- Disable or restrict lateral-movement protocols org-wide if scope is unclear (SMB between workstations, RDP, unnecessary admin shares) until scope is confirmed.
- Rotate all credentials/secrets/certificates the attacker may have accessed.

## 4. Eradication

- Do not restore/rebuild until root cause and full scope (all persistence mechanisms, backdoors, webshells) are identified — reinfection from an unaddressed foothold is the most common ransomware recurrence cause.
- Remove all identified malware, scheduled tasks, services, and persistence mechanisms.
- Patch or remediate the confirmed initial access vector before reconnecting any system.
- Validate backups are clean (predate compromise, scanned for malware) before use.

## 5. Recovery

- Rebuild affected systems from known-clean images/backups rather than "cleaning in place" where feasible.
- Restore in priority order: identity/authentication infrastructure → core business systems → general endpoints.
- Apply heightened monitoring (minimum 30 days) on restored systems and the confirmed initial access vector.
- Do not reconnect restored systems to the network until validated clean and patched.

## 6. Ransom Decision (if applicable)

- Payment decisions are made by Executive Leadership and Legal, **never** by SOC/IR staff — SOC provides technical facts only (decryptor availability, backup viability, data sensitivity of exfiltrated data).
- If law enforcement (FBI/local CERT) involvement is pursued, coordinate through Legal before any contact.
- Do not communicate directly with threat actors without Legal/Executive authorization.

## 7. Communication

- Legal engaged immediately — likely regulatory notification obligations if data was exfiltrated.
- Cyber insurance carrier notified per policy terms (often required within a specific window — check policy).
- Internal stakeholder updates per Section 6.4 of the parent protocol; external comms via Legal/PR only.

## 8. Post-Incident

- Full timeline reconstruction: initial access → dwell time → lateral movement → detonation.
- Identify and remediate the detection gap that allowed dwell time before detonation.
- Update EDR/SIEM detections for the observed TTPs (map to MITRE ATT&CK).
- Review backup strategy: immutability, offline/air-gapped copies, restore-time testing.
