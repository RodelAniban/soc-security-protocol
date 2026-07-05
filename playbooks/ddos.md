# Playbook: Distributed Denial of Service (DDoS)

**Default Severity:** Sev2, escalating to Sev1 if a revenue-critical or customer-facing service is fully unavailable.
**Incident Commander required:** Yes, if customer-facing impact exceeds 15 minutes or mitigation requires infrastructure changes.

## 1. Triggers / Indicators

- Sudden spike in inbound traffic volume/connection rate to a specific service or IP range
- Availability monitoring/synthetic checks failing; customer reports of slow or unreachable service
- Upstream ISP/CDN/DDoS-protection provider alert
- Traffic pattern consistent with volumetric flood (UDP/ICMP/amplification), protocol attack (SYN flood), or application-layer flood (HTTP GET/POST flood)

## 2. Detection & Analysis

1. Confirm this is malicious flood traffic and not a legitimate traffic spike (marketing event, viral content, misconfigured internal client) — check traffic source diversity, request patterns, and correlate with any planned events.
2. Identify attack type and target: which service/IP/domain, and layer (network volumetric vs. application-layer).
3. Determine attack source characteristics: single source vs. botnet, spoofed vs. real source IPs, geographic distribution.
4. Assess current capacity headroom and existing mitigation posture (CDN, scrubbing service, rate limiting already in place).

## 3. Containment / Mitigation

- Engage upstream DDoS protection/scrubbing provider (CDN, cloud provider DDoS protection, or ISP) immediately if traffic exceeds local mitigation capacity.
- Apply rate limiting, connection limits, and geo/IP-reputation blocking at the edge (WAF/load balancer/firewall) for confirmed malicious sources.
- For application-layer attacks: enable CAPTCHA/JS-challenge on affected endpoints, tighten WAF rules for the observed request pattern.
- Fail over to backup/scaled infrastructure or enable auto-scaling if the attack is volumetric and mitigation capacity is limited.
- Avoid null-routing/blackholing production traffic unless it is the only way to protect broader infrastructure (this itself causes an outage — treat as last resort).

## 4. Eradication

- Not typically applicable in the traditional sense (no foothold to remove) — focus is mitigation and monitoring for attack cessation or escalation/pivot (DDoS is sometimes a smokescreen for a separate intrusion; verify no concurrent compromise activity during the noise).

## 5. Recovery

- Gradually remove emergency mitigations (rate limits, CAPTCHA) once attack traffic subsides, monitoring for recurrence.
- Validate service performance/availability returns to baseline.

## 6. Communication

- Status page/customer communication coordinated with Communications team for any customer-visible outage.
- Notify DDoS protection provider/ISP account team for post-attack analysis if using a managed service.
- Internal stakeholder updates per the standard cadence in the parent protocol.

## 7. Post-Incident

- Review whether existing DDoS protection capacity/configuration was sufficient; adjust thresholds and auto-mitigation rules.
- Confirm no secondary compromise occurred during the attack window (check for unrelated suspicious activity that may have used the DDoS as cover).
- Update runbooks with specific mitigation steps that worked for this attack pattern.
