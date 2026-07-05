# Playbook: Cloud Account / Identity Compromise

**Default Severity:** Sev2, escalating to Sev1 if a privileged/root-equivalent identity is compromised or unauthorized resources were provisioned (e.g., cryptomining, data access at scale).
**Incident Commander required:** Yes, upon confirmed compromise of a privileged cloud identity or control-plane action.

## 1. Triggers / Indicators

- Cloud provider native alert (e.g., GuardDuty, Microsoft Defender for Cloud, Security Command Center) for anomalous API activity
- Impossible-travel or anomalous sign-in to cloud console/CLI
- Unexpected IAM changes: new users/roles/policies, privilege escalation, disabled logging (e.g., CloudTrail/Activity Log stopped)
- Unrecognized resource creation (compute instances, especially in unused regions — common cryptomining pattern), API keys/access keys created
- Cost anomaly alert (sudden spend spike, often the first sign of cryptomining abuse)

## 2. Detection & Analysis

1. Identify the compromised identity: user, service account, or API/access key, and how it was obtained (phishing, leaked key in a public repo, credential stuffing, misconfigured trust policy).
2. Review cloud audit logs (CloudTrail / Azure Activity Log / GCP Audit Logs) for the full timeline of actions taken with the compromised identity.
3. Enumerate blast radius: what permissions did the identity have, what resources/data could it reach, what was actually accessed or modified.
4. Check for persistence mechanisms: new IAM users/roles, added trust relationships, new access keys, modified security groups/firewall rules, disabled logging/monitoring.
5. Check for resource abuse: unauthorized compute instances, storage buckets made public, unusual outbound data transfer.

## 3. Containment

- Disable/revoke the compromised credential immediately: deactivate access keys, revoke active sessions/tokens, disable the user/service account.
- Apply an explicit deny policy as an immediate stop-gap if full account disablement isn't instantly possible.
- Isolate or terminate unauthorized resources (rogue compute instances, exposed storage) — snapshot/image first if forensic value is needed.
- Re-enable and lock down any disabled logging/monitoring immediately.
- Rotate any secrets the compromised identity had access to (stored in secrets manager, environment variables, config).

## 4. Eradication

- Remove all attacker-created IAM artifacts: users, roles, policies, trust relationships, access keys.
- Close the root cause: revoke/rotate a leaked key, fix an overly permissive trust policy or role assumption path, remediate the phished/reused credential.
- Audit for similar misconfigurations elsewhere in the environment (e.g., other roles with the same excessive trust policy).

## 5. Recovery

- Re-provision the legitimate identity with least-privilege access, MFA enforced, and monitoring in place.
- Validate all resources are back to a known-good, authorized state; decommission any abuse-created infrastructure fully (including from billing).
- Heightened monitoring on the account and related resources for 30 days.

## 6. Communication

- Notify cloud provider's security/abuse/support team if the incident involves shared infrastructure abuse (e.g., outbound attack traffic, cryptomining affecting shared resources) or if provider assistance is needed for investigation.
- Legal/Finance informed if there is a material cost impact (cryptomining, resource abuse) or if customer data in the cloud environment was exposed — coordinate with [Data Exfiltration](data-exfiltration.md) playbook if applicable.

## 7. Post-Incident

- Review IAM least-privilege posture: remove standing broad permissions, adopt just-in-time elevation where possible.
- Ensure key/credential leak scanning (e.g., secret-scanning on code repos) is in place if the root cause was a leaked key.
- Update cloud security posture management (CSPM) rules and native detection (GuardDuty/Defender/SCC) tuning based on this incident's pattern.
- Confirm billing/cost anomaly alerting is enabled going forward as an early-warning signal.
