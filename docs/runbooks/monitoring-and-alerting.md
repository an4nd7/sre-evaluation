# Runbook: Monitoring and Alerting

## Purpose
Monitor application health, Kubernetes infrastructure, and application logs.

## 1. Access Grafana
URL: http://54.206.97.42:3000

## 2. Application Monitoring
Open the Application Monitoring Dashboard.

Monitor:
- HTTP Request Rate
- HTTP 5xx Error Rate
- Application CPU Usage
- Application Memory Usage
- Node.js Event Loop Lag
- Application Logs

## 3. Kubernetes Infrastructure Monitoring
Open the Kubernetes Infrastructure Monitoring Dashboard.

Monitor:
- Kubernetes Pod Status
- Kubernetes Pod Restarts
- Kubernetes Ready Pods
- Kubernetes CPU Usage
- Kubernetes Memory Usage

## 4. Prometheus Queries

HTTP Request Rate:

sum(rate(http_requests_total{namespace="sre"}[5m]))

HTTP 5xx Error Rate:

sum(rate(http_requests_total{namespace="sre",status=~"5.."}[5m])) or vector(0)

Pod Restarts:

sum by (pod) (increase(kube_pod_container_status_restarts_total{namespace="sre"}[1h]))

## 5. Loki Log Queries

All application namespace logs:

{namespace="sre"}

Application container logs:

{namespace="sre", container="sre-microservice"}

## 6. Alert Rules

High CPU Usage:
Alert when application CPU usage exceeds 0.8 cores.

High Memory Usage:
Alert when application memory usage exceeds 500 MiB.

Both alerts use a one-minute evaluation interval and a one-minute pending period.

## 7. Incident Response

When an alert fires:
1. Open the relevant Grafana dashboard.
2. Check application and Kubernetes metrics.
3. Inspect application logs in Explore.
4. Check pod status and Kubernetes events.
5. Identify the cause and take corrective action.
6. Verify recovery through dashboards and logs.
7. Document the incident and resolution.
