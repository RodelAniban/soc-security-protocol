# Security Operations Center (SOC) Protocol

**Classification:** Internal / Confidential
**Framework Alignment:** NIST Cybersecurity Framework (CSF) & NIST SP 800-61 Rev. 2 (Computer Security Incident Handling Guide)
**Version:** 1.0
**Owner:** SOC Manager / CISO
**Review Cycle:** Annually, or after any Severity 1 incident

---

## 1. Purpose and Scope

This protocol defines how the Security Operations Center (SOC) monitors, detects, analyzes, responds to, and recovers from cybersecurity threats. It governs SOC personnel, processes, and tooling, and applies to all systems, networks, applications, and data owned or operated by the organization, including third-party/cloud environments under organizational control.

This document is structured around the five NIST CSF functions — **Identify, Protect, Detect, Respond, Recover** — with incident handling procedures mapped to the four phases of NIST SP 800-61: **Preparation; Detection & Analysis; Containment, Eradication & Recovery; Post-Incident Activity**.

---

## 2. Governance and Roles

### 2.1 Organizational Structure

| Role | Responsibility |
|---|---|
| CISO / Head of Security | Owns overall security posture, approves protocol changes, reports to executive leadership/board |
| SOC Manager | Day-to-day SOC operations, staffing, escalation authority, KPI reporting |
| Incident Commander (IC) | Assigned per major incident; single point of decision-making during active response |
| Tier 1 Analyst (Triage) | Initial alert monitoring, triage, and classification |
| Tier 2 Analyst (Investigator) | Deep investigation, correlation, containment actions |
| Tier 3 Analyst / Threat Hunter | Advanced analysis, malware/forensics, proactive threat hunting, detection engineering |
| Detection Engineer | Builds/tunes detection rules, manages SIEM content, reduces false positives |
| IR Lead | Coordinates cross-functional response for confirmed incidents |
| Legal / Compliance Liaison | Advises on regulatory, breach notification, and law enforcement matters |
| Communications/PR Liaison | Manages internal and external messaging during incidents |

### 2.2 RACI Summary

| Activity | T1 | T2 | T3 | SOC Manager | IC | Legal |
|---|---|---|---|---|---|---|
| Alert triage | R | C | I | A | I | - |
| Investigation | C | R | C | A | I | - |
| Containment decision | I | C | C | A | R | C |
| Executive notification | I | I | I | C | R | C |
| Regulatory/breach notification | - | - | I | C | C | R |

(R = Responsible, A = Accountable, C = Consulted, I = Informed)

### 2.3 Shift Structure

- SOC operates [24x7 / follow-the-sun / business hours — *specify per org*].
- Minimum staffing per shift: 1x Tier 1, 1x Tier 2 on-call, 1x shift lead.
- Formal **shift handover** required at every transition (see Section 9).

---

## 3. Identify

### 3.1 Asset Inventory

- All in-scope assets (endpoints, servers, network devices, cloud resources, SaaS applications, identities) must be registered in the asset management system with owner, criticality rating, and data classification.
- Asset inventory reconciled against log source inventory monthly — any monitored asset not producing expected telemetry is flagged as a detection gap.

### 3.2 Risk and Threat Context

- Maintain a current threat model informed by MITRE ATT&CK, industry ISACs, and threat intelligence feeds relevant to the organization's sector.
- Crown-jewel assets (identity providers, domain controllers, code signing infrastructure, financial systems, customer data stores) are explicitly identified and receive elevated monitoring and response priority.

---

## 4. Protect

### 4.1 SOC Access Control

- Access to SOC tooling (SIEM, EDR console, case management, threat intel platform) is role-based, least-privilege, and requires MFA.
- All analyst actions in security tools are logged and are themselves monitored (SOC-on-SOC oversight) to detect insider misuse.
- Privileged SOC accounts (admin access to EDR/SIEM) require just-in-time elevation and are reviewed quarterly.
- SOC physical/virtual workspace: dedicated, access-controlled; screens not visible to unauthorized personnel; clean-desk policy for printed material.

### 4.2 Data Handling Within the SOC

- Evidence and case data are stored in the case management system only; no export to personal devices, unmanaged cloud storage, or removable media.
- Chain-of-custody form required for any evidence that may support legal, HR, or law enforcement action (see Appendix B).
- Data retention: alert data and logs retained per the organization's log retention policy (recommended minimum 12 months hot/searchable, longer in cold storage where regulation requires).

### 4.3 Secure Tooling Baseline

- All SOC systems are hardened per organizational baseline (CIS Benchmarks or equivalent), patched on the standard cycle, and covered by change management.
- Threat intel feeds and detection content sources are vetted before ingestion.

---

## 5. Detect

### 5.1 Monitoring Scope

The SOC ingests and monitors, at minimum:

- Endpoint (EDR/XDR) telemetry
- Network (IDS/IPS, NetFlow, DNS, proxy/firewall logs)
- Identity (IdP/SSO, directory services, MFA, privileged access management)
- Cloud/SaaS control-plane and audit logs
- Email security gateway
- Application and database audit logs for crown-jewel systems

### 5.2 Detection Engineering

- Detection use cases are mapped to MITRE ATT&CK techniques; coverage gaps are tracked and prioritized.
- New detections go through: hypothesis → build → test against known-good/known-bad data → tune for false-positive rate → deploy → document in the detection catalog.
- Detection content reviewed at least quarterly for relevance and fidelity.

### 5.3 Alert Handling SLAs

| Severity | Initial Triage | Escalation to IC (if confirmed) | Stakeholder Notification |
|---|---|---|---|
| Critical (Sev1) | 15 minutes | Immediate | Within 1 hour |
| High (Sev2) | 30 minutes | Within 1 hour | Within 4 hours |
| Medium (Sev3) | 4 hours | Within 8 hours | Next business day |
| Low (Sev4) | 24 hours | As needed | Weekly summary |

Severity definitions are detailed in Appendix A.

---

## 6. Respond (Incident Handling Lifecycle — NIST SP 800-61)

### 6.1 Preparation

- Maintain an up-to-date Incident Response Plan and current contact/escalation lists, along with incident-type-specific [playbooks](playbooks/README.md) (ransomware, phishing/BEC, data exfiltration, insider threat, DDoS, cloud account compromise).
- Maintain forensic readiness: EDR isolation capability, log retention sufficient for investigation, pre-approved forensic imaging tooling.
- Conduct tabletop exercises at least twice yearly; update playbooks based on lessons learned.

### 6.2 Detection & Analysis

1. Alert fires or is reported (via monitoring, user report, threat intel, or external notification).
2. Tier 1 performs initial triage: validate alert, gather context (asset criticality, user, prior history), assign initial severity.
3. If suspicious/confirmed, escalate to Tier 2 for investigation: scope (what/where/when), determine root cause, identify indicators of compromise (IOCs), and affected assets/accounts.
4. Formally declare an "Incident" once malicious activity or policy violation is confirmed; open a case in the case management system with a unique incident ID.
5. Assign Incident Commander for Sev1/Sev2 incidents.

### 6.3 Containment, Eradication, and Recovery

- **Short-term containment:** isolate affected host(s)/account(s)/network segment to stop spread without destroying evidence (e.g., EDR network isolation, disable compromised credentials, block malicious IOCs at perimeter).
- **Evidence preservation:** capture volatile data and forensic images before remediation where investigation value is high.
- **Long-term containment:** apply temporary compensating controls (e.g., rebuild vs. patch decision, segment isolation) while a permanent fix is prepared.
- **Eradication:** remove malware/persistence mechanisms, close the exploited vulnerability or misconfiguration, rotate compromised credentials/secrets/certificates.
- **Recovery:** restore systems from known-clean backups or rebuilds, validate integrity, monitor closely (heightened watch period, minimum 14 days for Sev1/Sev2) before returning to normal operations.
- All containment/eradication actions require IC sign-off for Sev1/Sev2 and are logged in the case timeline.

### 6.4 Communication During an Incident

- Internal updates to stakeholders at a cadence set by the IC (minimum hourly for Sev1).
- Legal/Compliance engaged immediately for any suspected data breach, regulated data exposure, or activity involving law enforcement.
- External communication (customers, regulators, press) is coordinated solely through Legal and Communications — SOC/IR personnel do not communicate externally without sign-off.
- Breach notification timelines are tracked against applicable regulatory requirements (e.g., GDPR 72-hour, state breach laws, sector-specific rules) as determined by Legal.

---

## 7. Recover / Post-Incident Activity

- **After-Action Review (AAR):** conducted within 5 business days of incident closure for Sev1/Sev2. Covers timeline, what worked, what didn't, root cause, and control gaps.
- **Lessons Learned → Action Items:** each AAR produces tracked remediation items (detection gap closure, process fix, tooling change) with owners and due dates.
- **Playbook and detection updates:** incorporate new IOCs/TTPs into detection content and threat intel repository.
- **Final incident report:** documented and archived, including cost/impact estimate, timeline, and root cause, for audit and compliance purposes.

---

## 8. Escalation Matrix

| Trigger | Escalate To | Timeframe |
|---|---|---|
| Confirmed Sev1 incident | SOC Manager, IC, CISO | Immediate |
| Suspected data breach | Legal, CISO, IC | Immediate |
| Ransomware/ widescale encryption | CISO, Executive Leadership, IC, Legal | Immediate |
| Insider threat suspicion | SOC Manager, HR, Legal | Immediate, restricted distribution |
| Law enforcement contact needed | CISO, Legal | Before any external contact is made |
| SOC tooling/detection failure | SOC Manager, Detection Engineering | Within 1 hour of discovery |

---

## 9. Shift Handover Procedure

At every shift change, the outgoing analyst must document and verbally brief:

1. Open cases and their current status/next action
2. Any alerts in progress or pending triage
3. Known false-positive patterns active in the current period
4. Tooling issues or outages affecting visibility
5. Any items requiring the incoming shift's immediate attention

Handover is logged in the shift log within the case management system; incoming lead acknowledges receipt.

---

## 10. Metrics and KPIs

Tracked monthly and reported to leadership:

- Mean Time to Detect (MTTD)
- Mean Time to Acknowledge (MTTA)
- Mean Time to Respond/Contain (MTTR)
- Alert volume vs. true-positive rate (false-positive rate trend)
- Detection coverage against MITRE ATT&CK
- SLA adherence by severity tier
- Number of incidents by category/severity, month over month
- Tabletop/training completion rate

---

## 11. Training and Exercises

- All SOC analysts complete onboarding certification on tooling and this protocol before working unsupervised.
- Ongoing training: minimum quarterly, covering new TTPs, tool updates, and playbook changes.
- Tabletop exercises: minimum semi-annual, covering at least one high-impact scenario (ransomware, major breach) per year.
- Purple-team/adversary emulation exercises: recommended annually to validate detection coverage.

---

## 12. Protocol Maintenance

- This protocol is reviewed at minimum annually, and immediately after any Sev1 incident or major infrastructure change.
- Change owner: SOC Manager. Approval: CISO.
- Version history maintained in Appendix C.

---

## Appendix A: Severity Definitions

| Severity | Definition | Example |
|---|---|---|
| Sev1 – Critical | Active compromise with significant business impact, widespread, or affecting crown-jewel systems | Ransomware detonation, confirmed domain admin compromise, active data exfiltration |
| Sev2 – High | Confirmed malicious activity, contained scope, limited business impact so far | Single endpoint malware with C2 beaconing, confirmed account takeover |
| Sev3 – Medium | Suspicious activity requiring investigation, no confirmed compromise | Anomalous login pattern, policy violation, low-confidence alert cluster |
| Sev4 – Low | Informational, or confirmed benign/expected activity | Failed phishing attempt blocked at gateway, expected admin activity flagged by rule |

## Appendix B: Chain of Custody Template

- Incident ID:
- Evidence description:
- Collected by / date / time:
- Collection method/tool:
- Storage location:
- Transferred to (name/date/time) — repeat per transfer:
- Final disposition:

## Appendix C: Version History

| Version | Date | Author | Summary of Changes |
|---|---|---|---|
| 1.0 | 2026-07-05 | SOC Manager | Initial protocol issued |
