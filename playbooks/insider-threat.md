# Playbook: Insider Threat

**Default Severity:** Sev2, escalating to Sev1 if crown-jewel data/systems or large-scale sabotage is involved.
**Incident Commander required:** Yes. **Distribution of this case is restricted** to IC, SOC Manager, HR, Legal, and CISO only — do not discuss in general SOC channels.

## 1. Triggers / Indicators

- UEBA/DLP alert: abnormal bulk data access/download by an employee, especially outside normal role or shortly before/after resignation
- Access to systems/data outside job function with no business justification
- Use of unauthorized personal cloud storage, USB devices, or personal email for company data
- HR-flagged risk factors (recent termination notice, performance action, reported grievance) combined with unusual system activity
- Tampering with logs, disabling security tooling on own endpoint, or unusual after-hours access patterns

## 2. Detection & Analysis

1. **Engage HR and Legal before any investigative action beyond passive log review.** Insider cases carry employment-law and evidentiary requirements that differ from external-threat cases.
2. Investigation is conducted quietly: no alerts, tickets, or communications visible to the subject or their direct colleagues.
3. Establish facts only from existing logs/telemetry — do not proactively interview colleagues or the subject without HR/Legal present.
4. Determine scope: what data/systems were accessed, whether data left the environment (coordinate with [Data Exfiltration](data-exfiltration.md) playbook if so), and duration of the activity.
5. Assess intent indicators where available (e.g., searches for "how to bypass DLP," mass renaming/copying before departure) but avoid speculative conclusions in written case notes — stick to observed facts.

## 3. Containment

- Containment actions (access revocation, account disablement) are **timed and approved jointly by HR, Legal, and IC** — premature action can tip off the subject or create legal exposure (e.g., wrongful termination claims if done without proper process).
- If risk of imminent harm/data destruction is high, HR/Legal may authorize immediate access suspension concurrent with an HR action (e.g., termination meeting).
- Preserve the subject's device, accounts, and access logs before any account changes — forensic image if data destruction/theft is suspected and legal action is possible.

## 4. Eradication / Recovery

- Standard for terminated or transitioned employees: full access revocation across all systems (identity provider, VPN, badge, SaaS apps, shared credentials) at the coordinated time.
- Recover or wipe company data from personal devices/accounts per acceptable use policy and applicable law (Legal to confirm process).
- Review and revoke any shared credentials or access the individual may have distributed to others.

## 5. Communication

- Strictly need-to-know: IC, SOC Manager, HR, Legal, CISO. No broader internal distribution.
- External communication (law enforcement, former employee's new employer, customers if data was involved) is Legal's decision only.
- If data exfiltration is confirmed, breach notification assessment runs in parallel per the [Data Exfiltration](data-exfiltration.md) playbook.

## 6. Post-Incident

- Joint debrief with HR/Legal/IC — lessons learned focus on process (was offboarding timely? was access appropriately scoped pre-incident?) rather than blame.
- Review access entitlements: was the individual over-privileged relative to role (supports least-privilege/access-review improvements)?
- Update offboarding checklist/automation if the incident revealed a gap (e.g., delayed access revocation after termination notice).
- All records retained per Legal's guidance, given potential for employment litigation.
