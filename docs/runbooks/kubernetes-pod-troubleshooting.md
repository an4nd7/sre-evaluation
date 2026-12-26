# Runbook: Kubernetes Pod Troubleshooting

## Purpose
Identify and resolve Kubernetes pod failures in the SRE application.

## 1. Check Pod Status

kubectl get pods -n sre

## 2. Describe an Unhealthy Pod

kubectl describe pod <pod-name> -n sre

Check Events, Conditions, and container status.

## 3. Check Application Logs

kubectl logs <pod-name> -n sre

For previous container logs after a restart:

kubectl logs <pod-name> -n sre --previous

## 4. Check Deployment Status

kubectl get deployment sre-microservice -n sre

## 5. Check Kubernetes Events

kubectl get events -n sre --sort-by='.lastTimestamp'

## 6. Check Container Restarts

kubectl get pods -n sre

Investigate pods with increasing restart counts.

## 7. Verify Application Recovery

kubectl get deployment,pods -n sre

Confirm that the deployment is available and the application pod is Running and Ready.

## Escalation
If the pod remains unhealthy:
- Inspect container logs and Kubernetes events.
- Check image availability and configuration.
- Verify resource limits and health probes.
- Escalate persistent failures to the SRE team.
