<div align="center"><img src="../assets/task-5.svg" alt="Task 5" width="600"/></div>

# Task 5 — Health Checks, Rolling Releases & GitOps with Argo CD

[GitOps repository and chart](https://github.com/OmarAbdo74-B1/webapp-gitops) · [Original assignment](https://github.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/tree/master/task-session-5)

![Original course architecture](https://raw.githubusercontent.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/master/task-session-5/images/architecture.png)

## Implementation

Three-node k3d/K3s cluster with Traefik instead of Minikube/Calico. Two API replicas, one MySQL writer and two readers, static 2Gi RWO hostPath storage pinned to agent-1. Argo CD chart 10.20.12, Application webapp and restricted AppProject. Secrets bootstrapped privately. Fresh baseline deployed directly by Argo CD; no existing Helm release migrated.

API startup/liveness use /health; readiness uses /ready for task5 and /health for task3. MySQL startup/liveness use mysqladmin ping; readiness uses SELECT 1. RollingUpdate maxSurge 1, maxUnavailable 0, preStop sleep 5, termination grace 30 seconds. PDB minAvailable 1. Automated prune and selfHeal enabled.

## Verification

| Test | Observed result |
|---|---|
| Release | Successful task3 and task5 responses during transition |
| Self-heal | Manual scale from 2 to 5 reverted to 2 |
| Rollback | d0eefb9 restored task3 |
| Re-release | 5e06789 restored task5 |
| Drain | server-0 drained, API rescheduled to agent-1 |
| Final | Three Ready nodes, five Ready pods, Synced/Healthy, /ready successful, task5, PDB allows one disruption |

## Troubleshooting

- ImagePullBackOff: missing local API images; published both tags to Docker Hub (omarabdo4/webapp-api).
- MySQL InnoDB initialization failure: backed up old directories inside storage node and initialized clean directories.
- Resource contention: temporarily stopped separate kubeadm workloads.
- Git revert blocked by whitespace-only local changes: inspected diff and restored file.
- Drain: temporary readiness loss, followed by successful recovery.

## Limitations

An earlier request timeout occurred and both API pods were temporarily unready during drain. Full availability log was missing; zero downtime cannot be certified. Historical MySQL data preservation and replication thread status were not independently verified. Node-local storage is not HA. Screenshots pending attachment.

Original assignment and architecture: MLOps MENA Community.
