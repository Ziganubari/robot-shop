  # Capstone 2: Keep it Running 
I deployed the Robot Shop microservice app on AKS and added monitoring, logging, tracing and an alert. I ran an incident drill and wrote it up

## Architecture

```mermaid 
flowchart LR
LG[load-gen] --> WEB[web]
WEB --> SVC[catalogue, user, cart, payment, shipping, dispatch]
SVC --> DBI[(mongodb, redis, mysql, rabbitmq)]
SVC -.metrics.-> PROM[Prometheus]
SVC -.logs.-> FB[FluentBit] --> LOKI[Loki]
SVC -.traces.-> JAE[Jaeger]
PROM --. GRAF[Grafana]
LOKI --> GRAF
GRAF --> |alert|
 SLACK[Slack]
```
## What is where

| Goal | Tool | Where |
| ---- | ---- | ----- |
| Deploy and Traffic | Robot Shop Helm Chart and load-gen | `K8s/helm` |
| Metrics dashboard | kube-promethesus-stack, Grafana | Robot Shop Observability |
| Logs | Fluent Bit to Loki | Grafana, query `{namespace="robot-shop"}` |
| Traces | Jaegar | port 16686 |
| SLO and error budget | Written policy | `docs/slo-error-budget-policy.md` |
| Alerts | Grafana rule to Slack | RobotShopPodFailed |
| Runbook | Steps to fix | `docs/runbook-redis-pending.md` |
| Drill | Redis pod pending | `docs/incident-drill-report.md` |

## Run it

```bash
az aks get-credentials --resource-grouo rg-voting --name aks-voting --overwrite-existing
kubectl create namespace robot-shop
helm upgrade --install monitoring promethesus-community/kube-prometheus-stack -n monitoring --create-namespace 
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

AKS has no StorageClass called standard. Redis needs it changed to default (see the drill report).

## Secerts 

The Slack webhook is stored only inside Grafana, never in Git. No cloud keys are in this repo. The Instana agent settings were removed.

## Shutdown

Close Grafana and port-forwards, then run terraform destroy in the Capstone 1 terraform folder 
