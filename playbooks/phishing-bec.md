# Playbook: Phishing / Business Email Compromise (BEC)

**Default Severity:** Sev3 (reported, unconfirmed click/compromise) escalating to Sev2/Sev1 upon confirmed credential compromise, mailbox access, or fraudulent transaction.
**Incident Commander required:** Yes, if account compromise or financial fraud is confirmed.

## 1. Triggers / Indicators

- User-reported suspicious email
- Email gateway/secure email gateway (SEG) alert
- Anomalous mailbox activity: new inbox rules (auto-forwarding, delete-on-read), impossible-travel logins, OAuth app consent grants
- Finance team flags an unusual wire transfer or vendor payment-detail change request
- Multiple users reporting similar lures (indicates a targeted campaign)

## 2. Detection & Analysis

1. Retrieve and analyze the email: headers (SPF/DKIM/DMARC results, originating IP), links (sandbox detonation), attachments (sandbox/static analysis).
2. Determine campaign scope: search mail logs for the same sender/subject/URL/attachment hash across all mailboxes.
3. If a user clicked/entered credentials: treat the account as compromised — check for:
   - New/modified inbox rules
   - Sign-in logs for anomalous location/device/impossible travel
   - OAuth application consents granted
   - Sent-mail folder for further phishing sent from the compromised account
4. If BEC (financial fraud) is suspected: identify what financial action was requested/taken and to which destination account.

## 3. Containment

- Block sender domain/address and malicious URLs/attachment hashes at the email gateway org-wide.
- Purge the malicious email from all mailboxes it was delivered to (SEG/mail admin tooling).
- For a confirmed compromised account:
  - Force password reset and revoke all active sessions/refresh tokens immediately.
  - Remove any malicious inbox rules and revoke unauthorized OAuth app consents.
  - Enforce/verify MFA is enabled and re-registered (assume MFA device may also be attacker-controlled if self-service MFA reset was abused).
- For BEC financial fraud: immediately contact the receiving bank and your own bank's fraud department to attempt a recall/hold — time is critical (best chance of recovery is within hours).

## 4. Eradication

- Confirm no persistence remains: mailbox rules, delegate access grants, OAuth app registrations, forwarding addresses.
- Review and remove any lateral access the compromised account may have enabled (e.g., if credentials were reused elsewhere).

## 5. Recovery

- Restore normal mailbox access once cleaned and MFA re-verified.
- Notify the affected user and their manager; provide guidance if any secondary impact (other accounts using same password).
- Heightened monitoring on the account for 14 days.

## 6. Communication

- Finance and Legal notified immediately for any BEC involving attempted or completed funds transfer.
- If a vendor/customer's compromised account was used against your organization (or vice versa), notify the counterparty's security team.
- Broader user awareness notice if a campaign hit many users (without revealing sensitive investigation detail).

## 7. Post-Incident

- Add IOCs (sender infrastructure, URLs) to email gateway and threat intel repository.
- If click/report rates indicate a training gap, feed into phishing awareness program.
- Review and tighten controls exploited: OAuth app consent policy, inbound mail authentication (DMARC enforcement), out-of-band verification requirement for payment-detail changes.
