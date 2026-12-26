# Failure Simulation 1: Kubernetes Pod Deletion

## Objective
Verify Kubernetes self-healing by intentionally deleting the application pod.

## Environment
- Application: sre-microservice
- Namespace: sre
- Platform: Kubernetes (k3s)
- Deployment replicas: 1

## Failure Injection
Command:
kubectl delete pod sre-microservice-58dff69b-t6vvl -n sre

The running application pod was intentionally deleted.

## Detection
Kubernetes Deployment controller detected that the number of available replicas was below the desired replica count.

## Recovery
Kubernetes automatically created a replacement pod.

Replacement pod:
sre-microservice-58dff69b-kk7xm

Final status:
- Deployment: 1/1 Available
- Pod: 1/1 Running
- Container restarts: 0
- Application logs: Normal

## Root Cause
The pod was intentionally deleted as part of the failure simulation.

## Resolution
The Kubernetes Deployment controller automatically recreated the pod and restored the desired replica count.

## Preventive Measures
- Maintain Kubernetes Deployments with the required replica count.
- Configure readiness and liveness probes.
- Monitor pod status and availability through Grafana.
- Configure alerts for pod failures and restarts.

## Result
PASS - Kubernetes successfully recovered from pod deletion without manual pod recreation.
