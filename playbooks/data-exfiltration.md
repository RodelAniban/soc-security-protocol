# Playbook: Data Exfiltration

**Default Severity:** Sev2, escalating to Sev1 if regulated data (PII, PHI, PCI, IP, credentials) is confirmed exfiltrated at volume.
**Incident Commander required:** Yes, upon confirmation of data leaving the environment without authorization.

## 1. Triggers / Indicators

- DLP alert on sensitive data leaving via email, upload, USB, or cloud sync
- Unusual outbound data volume to an unfamiliar destination (network/proxy/NetFlow anomaly)
- Cloud storage/API logs showing bulk download or unusual API calls (e.g., mass S3 GetObject, SharePoint bulk download)
- Threat intel: data purportedly belonging to the org appears on a leak site, paste site, or dark web forum
- Database audit logs showing abnormal bulk query/export activity

## 2. Detection & Analysis

1. Identify what data was accessed/transferred: classification, volume, records affected, whether it includes regulated categories (PII, PHI, PCI, credentials, trade secrets).
2. Identify the vector: compromised account, insider, misconfigured public storage/API, malware/C2 channel, third-party/vendor breach.
3. Establish a timeline: first unauthorized access, duration, total volume moved, destination(s).
4. Determine whether the actor still has access (ongoing) or the exfiltration event has concluded.
5. Cross-reference with any related alerts (e.g., preceding phishing/account-compromise incident, insider-threat indicators).

## 3. Containment

- Cut off the exfiltration channel: disable the compromised account/API key, block the destination IP/domain, revoke exposed cloud credentials, or restrict the misconfigured storage bucket/share immediately.
- If insider-driven: coordinate with HR/Legal before confronting the individual (see [Insider Threat](insider-threat.md)) — do not tip off the suspect prematurely if further investigation or legal action is planned.
- Preserve forensic evidence (logs, access records) before any account is disabled or data is deleted, per chain-of-custody procedure (parent protocol Appendix B).

## 4. Eradication

- Close the vulnerability/misconfiguration that enabled exfiltration (fix ACLs/bucket policy, patch exploited flaw, remove unauthorized access grants).
- Rotate any credentials/API keys/certificates the actor had access to.
- Verify no additional exfiltration channels exist (check for other misconfigured resources of the same type across the environment).

## 5. Recovery

- Restore normal access/service once the exposure is closed and validated.
- Where feasible, determine whether exfiltrated data can be identified as accessed-but-not-downloaded vs. confirmed downloaded (affects notification scope).

## 6. Communication

- Legal engaged immediately to assess breach notification obligations (regulatory: GDPR/state law/sector-specific; contractual: customer/vendor agreements).
- Data owners and affected business units informed of scope and classification of exposed data.
- If third-party data (customer/partner) is involved, Legal determines notification timeline and method — SOC/IR does not contact external parties directly.
- Law enforcement engagement decision made by Legal/Executive leadership.

## 7. Post-Incident

- Full accounting of data scope (record counts, data types, individuals/entities affected) for notification and regulatory purposes.
- Root-cause fix validated (e.g., re-scan for similar misconfigurations org-wide).
- Update DLP rules and cloud security posture management (CSPM) policies to catch recurrence.
- If public leak occurred, monitor leak sites/dark web for further disclosure or reuse of the data.
