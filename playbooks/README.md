# Incident Response Playbooks

This directory contains incident-type-specific playbooks that supplement the general [SOC Security Protocol](../soc-security-protocol.md). Each playbook follows the NIST SP 800-61 Rev. 2 incident handling lifecycle (Preparation → Detection & Analysis → Containment/Eradication/Recovery → Post-Incident Activity) and assumes the roles, severity definitions (Appendix A), and escalation matrix (Section 8) defined in the parent protocol.

| Playbook | Use When |
|---|---|
| [Ransomware](ransomware.md) | Files encrypted, ransom note found, mass unusual file-modification activity |
| [Phishing / Business Email Compromise](phishing-bec.md) | Malicious email reported, credential harvesting, fraudulent wire transfer request, mailbox rule tampering |
| [Data Exfiltration](data-exfiltration.md) | Suspected or confirmed unauthorized transfer of sensitive data out of the environment |
| [Insider Threat](insider-threat.md) | Suspicious activity by an employee, contractor, or trusted third party |
| [DDoS](ddos.md) | Service degradation/outage from volumetric or application-layer flood traffic |
| [Cloud Account Compromise](cloud-account-compromise.md) | Compromised cloud identity, anomalous API/console activity, unauthorized resource creation |

## How to Use

1. Identify the matching playbook based on initial alert/report context. If more than one applies (e.g., phishing that leads to data exfiltration), run both in parallel under a single Incident Commander.
2. Playbooks are checklists, not scripts — analysts apply judgment; deviations are noted in the case timeline with rationale.
3. All actions taken are logged in the case management system, timestamped, with analyst identity.
4. On closure, complete the After-Action Review per Section 7 of the parent protocol.
