# SLO & Error Budget Policy — Robot Shop (`catalogue`)

- **Owner:** DevOps Capstone 2 (Individual)
- **Service in Scope:** `catalogue` (in `robot-shop` namespace)
- **Window:** 30-day rolling window
- **SLI (Availability):** Percentage of HTTP requests that do not return 5xx errors
- **SLO Target:** **99.0%** availability over 30 days
- **Error Budget:** **1.0%** allowed failure budget (~7.2 hours equivalent over 30 days, or 1% of requests)

## Error Budget Policy
- **> 50% remaining:** Normal feature releases and deployments.
- **20%–50% remaining:** Require peer/canary review before shipping changes.
- **< 20% remaining or exhausted:** Freeze non-critical feature deploys; prioritize reliability fixes, tests, and observability until budget recovers.

## Escalation & Runbook
- On-call channel: `#alerts` (Slack)
- Runbook: `docs/runbook-robot-shop.md` (mitigate first via rollback/restart/scale, inspect Prometheus/Loki/Jaeger, then write a blameless postmortem)
