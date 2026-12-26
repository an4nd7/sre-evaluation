# SRE Evaluation Project

## Overview
This project demonstrates deployment, monitoring, logging, alerting, CI automation, failure simulation, and incident documentation for a Node.js microservice running on Kubernetes.

## Technology Stack
- AWS EC2
- Ubuntu Linux
- Docker
- Kubernetes (k3s)
- Helm
- Prometheus
- Grafana
- Loki
- Promtail
- GitHub Actions
- Node.js

## Application
The Node.js microservice is deployed in the `sre` namespace using a Helm chart.

## Monitoring
Prometheus collects application and Kubernetes metrics.

Grafana dashboards:
1. Application Monitoring
2. Kubernetes Infrastructure Monitoring

## Logging
Loki collects Kubernetes pod logs through Promtail. Grafana Explore and the application monitoring dashboard display application logs.

## Alerting
Configured Grafana alerts:
- High CPU Usage
- High Memory Usage

## CI Pipeline
GitHub Actions automatically builds the Docker image when code is pushed to or a pull request targets the `main` branch.

Workflow: `.github/workflows/ci-cd.yml`

## Failure Simulations

### 1. Kubernetes Pod Deletion
Deleted the running application pod and verified automatic replacement by the Kubernetes Deployment controller.

### 2. Liveness Probe Failure
Configured an invalid health-check endpoint, observed HTTP 404 and automatic container restart, then restored `/health`.

## Documentation
- `docs/failure-simulation-1-pod-deletion.md`
- `docs/failure-simulation-2-liveness-probe.md`
- `docs/runbooks/kubernetes-pod-troubleshooting.md`
- `docs/runbooks/monitoring-and-alerting.md`

## Deployment Commands

Check application pods:

kubectl get pods -n sre

Check deployments:

kubectl get deployments -n sre

Check application logs:

kubectl logs -n sre deploy/sre-microservice --tail=50

Check Helm releases:

helm list -A

## Repository
https://github.com/an4nd7/sre-evaluation
