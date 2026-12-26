# Failure Simulation 2: Liveness Probe Failure

## Objective
Verify Kubernetes automatic container recovery when an application fails its liveness probe.

## Environment
- Application: sre-microservice
- Namespace: sre
- Platform: Kubernetes (k3s)
- Container port: 3000

## Failure Injection
The liveness probe endpoint was temporarily changed from /health to /failure-test.

Command:
kubectl patch deployment sre-microservice -n sre --type='json' -p='[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/httpGet/path","value":"/failure-test"}]'

## Detection
The application returned HTTP 404 for the invalid health endpoint.

Kubernetes generated an Unhealthy warning:
Liveness probe failed: HTTP probe failed with statuscode: 404

## Recovery
Kubernetes terminated and restarted the unhealthy container.

The original liveness probe endpoint was restored to /health.

## Final Verification
- Deployment: 1/1 Available
- Pod: 1/1 Running
- Liveness endpoint: /health
- Application logs: Normal

## Root Cause
The liveness probe was intentionally configured with an invalid endpoint during testing.

## Resolution
Restored the correct /health endpoint. Kubernetes recreated the application pod and the deployment returned to a healthy state.

## Preventive Measures
- Verify health-check endpoints before deployment.
- Monitor liveness and readiness probe failures.
- Configure alerts for repeated container restarts.
- Validate deployment configurations before applying changes.

## Result
PASS - Kubernetes detected the failed liveness probe and automatically restarted the container.
