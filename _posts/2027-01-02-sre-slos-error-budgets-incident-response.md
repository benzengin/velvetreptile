---
title: "SRE in Practice: SLOs, Error Budgets & Incident Response"
date: 2027-01-02 09:00:00 +0100
categories: [Tech, SRE]
tags: [sre, slo, error-budget, incident-response, reliability]
toc: true
---
{% raw %}
SRE is not a job title – it is a discipline. It is about defining reliability in measurable terms and using that measurement to make decisions.

This guide covers the three pillars: SLOs, error budgets, and incident response.

---

## 1. SLI, SLO, SLA: The Definitions

- **SLI (Service Level Indicator)** – the measurement. Example: request latency, error rate, availability.
- **SLO (Service Level Objective)** – the target. Example: 99.9% of requests succeed over 30 days.
- **SLA (Service Level Agreement)** – the contract. Example: 99.9% availability with penalties.

**Takeaway:** SLI is what you measure. SLO is what you promise yourself. SLA is what you promise the customer.

---

## 2. Choosing the Right SLI

Good SLIs are:

- **User-centric** – measure what the user experiences
- **Measurable** – you can actually collect the data
- **Actionable** – you can do something when it degrades

Examples:

- **Availability:** proportion of successful requests (HTTP 2xx/3xx) over total requests
- **Latency:** proportion of requests faster than 300ms
- **Error rate:** proportion of requests that return 5xx

**Takeaway:** If the SLI does not reflect user experience, it is not a good SLI.

---

## 3. Error Budgets: The Decision Tool

An error budget is the allowed amount of unreliability:

```
Error Budget = 1 - SLO
```

For a 99.9% SLO over 30 days, the error budget is **0.1%** – about 43 minutes of downtime per month.

**How to use it:**

- **Budget remaining** – you can deploy more aggressively
- **Budget exhausted** – freeze changes, focus on reliability
- **Budget burning fast** – alert and investigate

**Takeaway:** The error budget turns reliability into a shared decision, not a debate.

---

## 4. Burn-Rate Alerts

A burn-rate alert fires when the error budget is being consumed faster than expected.

Example: a 1-hour window with 14.4x burn rate means the entire monthly budget would be consumed in 2 days.

```yaml
- alert: HighErrorBurnRate
  expr: |
    (
      sum(rate(http_requests_total{status=~"5.."}[1h]))
      /
      sum(rate(http_requests_total[1h]))
    ) > (14.4 * 0.001)
  for: 5m
  labels:
    severity: critical
```

**Takeaway:** Burn-rate alerts are more actionable than raw error-rate alerts.

---

## 5. Incident Response: The Basics

An incident is any unplanned disruption to a service. The response has phases:

1. **Detect** – monitoring or user report
2. **Triage** – severity, impact, who is affected
3. **Mitigate** – stop the bleeding (rollback, failover, disable feature)
4. **Communicate** – status page, stakeholders
5. **Resolve** – restore service
6. **Postmortem** – blameless review, action items

**Takeaway:** Mitigate first, diagnose later. Restore service before you understand the root cause.

---

## 6. Blameless Postmortems

A postmortem is not about who caused the incident. It is about what allowed the incident to happen.

Questions to answer:

- What happened?
- What was the impact?
- What was the timeline?
- What went well?
- What went poorly?
- What actions will prevent recurrence?

**Takeaway:** Blameless does not mean accountability-free. It means focusing on systems, not people.

---

## Final Thoughts

SRE is about making reliability measurable and using that measurement to make decisions. SLOs define the target, error budgets define the trade-off, and incident response defines how you recover.

**What is your experience with SLOs and error budgets? Have they changed how your team makes deployment decisions?**
{% endraw %}
