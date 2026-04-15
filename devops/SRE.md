# SRE — Site Reliability Engineering

> Google's answer to "how do you run software reliably at scale?" Apply software engineering discipline to operations problems. Measure reliability, enforce it with data, eliminate toil.

---

## The SRE contract

```
SRE teams accept operational responsibility for a service IF:
- The service has defined SLOs
- The team has capacity to do engineering work (not just firefighting)
- Engineers on-call are not paged more than 2-3 times per shift

The error budget is the key mechanism:
- Budget remaining → ship features, take risks
- Budget exhausted → freeze risky changes, focus on reliability
```

## SLIs, SLOs, SLAs

```
SLI — Service Level Indicator
      A metric that measures reliability
      Examples: request success rate, latency p99, error rate

SLO — Service Level Objective
      A target for your SLI over a time window
      "99.9% of requests succeed over a rolling 30 days"

SLA — Service Level Agreement
      A contract with customers, with consequences if breached
      SLA is always more relaxed than your internal SLO

Error budget = 1 - SLO
  99.9% SLO → 0.1% error budget → 43.8 min/month downtime allowed
  99.99% SLO → 0.01% → 4.38 min/month
```

## Toil

```
Toil is manual, repetitive, automatable work that scales with traffic.
It has no lasting value. SREs should spend < 50% on toil.

Examples of toil:
- Manually restarting a crashed service
- Updating a config file on 20 servers by hand
- Responding to the same alert every Tuesday

Rule: if you handle the same alert 3 times, automate the response.
```

## Incident management

```
Severity levels:
SEV1 — complete outage, all hands
SEV2 — major degradation, on-call + escalation
SEV3 — partial degradation, on-call handles
SEV4 — minor issue, next business day

Incident roles:
Incident Commander (IC)   — coordinates, not debugging
Communications Lead       — updates stakeholders
Operations Lead           — does the technical work

Blameless post-mortem:
- Timeline of events
- What went wrong (not who)
- Why it wasn't caught earlier
- 3-5 action items with owners and deadlines
- Published within 48 hours
```

## Resources

| Resource | Level |
|---|---|
| [Google SRE book](https://sre.google/sre-book/) — free | All |
| [Google SRE Workbook](https://sre.google/workbook/) — free | Advanced |
| [Incident.io blog](https://incident.io/blog) | Advanced |
| [PagerDuty Incident Response](https://response.pagerduty.com) | Advanced |
