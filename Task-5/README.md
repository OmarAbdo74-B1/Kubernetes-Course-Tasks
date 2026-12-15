<div align="center">
<img src="../assets/task-5.svg" alt="Task 5" width="600"/>

# Health Checks, Rolling Releases & GitOps with Argo CD

**MLOps MENA Community | Kubernetes Course**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)

[Live GitOps repository](https://github.com/OmarAbdo74-B1/webapp-gitops) · [Original assignment](https://github.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/tree/master/task-session-5) · [Screenshot index](SCREENSHOTS.md)
</div>

## Overview

This lab extends Task 3 with health checks, graceful rolling releases, disruption budgets and declarative delivery using Argo CD. The objective is zero-downtime delivery; the final deployment recovered successfully, but observed interruptions prevent certifying that objective.

## Architecture

![Original course architecture](https://raw.githubusercontent.com/MLOpsMENACommunity/Kubernetes-Course-Tasks/master/task-session-5/images/architecture.png)

The diagram is the original course reference. The actual lab uses k3d/K3s with Traefik rather than Minikube/Calico.

```mermaid
flowchart LR
 G[GitHub GitOps] --> A[Argo CD]
 A --> H[Helm-rendered resources]
 C[Client] --> T[Traefik]
 T --> S[API Service]
 S --> P[FastAPI x2]
 P --> W[MySQL write Service]
 P --> R[MySQL read Service]
 R --> D[Read replicas x2]
 W --> M[Writer x1]
 D --> M
 M --> V[Node-local PV]
 D --> V
 H -. reconciles .-> P
 H -. reconciles .-> M
 H -. reconciles .-> D
```

| Component | Configuration |
|---|---|
| Cluster | k3d task3, one server and two agents |
| Namespace | webapp-stack |
| API | 2 replicas, omarabdo4/webapp-api:task5 |
| MySQL | webapp-mysql:task3, 1 writer + 2 readers |
| Storage | Static 2Gi RWO hostPath PV, agent-1 |
| Ingress | Traefik |
| Network isolation | Six NetworkPolicies |
| GitOps | Application webapp, automated prune/selfHeal |
| Argo CD Helm chart | 10.20.12 |
| Credentials | Private values and manually bootstrapped Secret |

## Repository layout

```text
Task-5/
  argocd/
  charts/webapp-stack/
  environments/dev/values.yaml
  screenshots/
    implementation/
    argocd-ui/
    verification/
    troubleshooting/
  README.md
  SCREENSHOTS.md
```

The chart is a submission snapshot; the separate GitOps repository is the live source of truth.

## Health checks and release strategy

| Workload | Startup | Liveness | Readiness |
|---|---|---|---|
| API | /health | /health | /ready (task5), /health (task3) |
| MySQL | mysqladmin ping | mysqladmin ping | SELECT 1 |

API startup: 2s period, 30 failures; liveness: 10s period, 3 failures; readiness: 5s period, 2 failures. MySQL startup allows initialization time. Readiness removes unready pods from service endpoints; liveness restarts failed containers. Database failures must not trigger API liveness restarts.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
terminationGracePeriodSeconds: 30
```

The container preStop hook sleeps five seconds. PDB minAvailable: 1 limits voluntary disruptions; it cannot guarantee availability during independent readiness failures or node crashes.

## Deployment workflow

The lab used a fresh cluster baseline deployed directly by Argo CD, rather than uninstalling an existing Task 3 Helm release. Prepare namespace, local MySQL image and private mysql-secret first. Install Argo CD with the pinned chart, then apply its project and application from the live GitOps repository.

```bash
helm lint charts/webapp-stack -f environments/dev/values.yaml
kubectl apply -f argocd/project.yaml
kubectl apply -f argocd/application.yaml
kubectl get application webapp -n argocd
kubectl get pods -n webapp-stack -o wide
helm list -n webapp-stack
kubectl port-forward -n kube-system svc/traefik 18080:80
```

Argo CD renders Helm templates without creating an application Helm release. The environment values select the image tag and readiness endpoint. Credentials are not supplied through the public environment values.

## Implementation evidence

### Cluster Nodes

![01-cluster-nodes](screenshots/implementation/01-cluster-nodes.png)

### Argocd Pods

![02-argocd-pods](screenshots/implementation/02-argocd-pods.png)

### Argocd Synced Healthy

![03-argocd-synced-healthy](screenshots/implementation/03-argocd-synced-healthy.png)

### Baseline Pods

![04-baseline-pods](screenshots/implementation/04-baseline-pods.png)

### Deployments

![05-deployments](screenshots/implementation/05-deployments.png)

### Persistent Storage

![06-persistent-storage](screenshots/implementation/06-persistent-storage.png)

### Services Ingress

![07-services-ingress](screenshots/implementation/07-services-ingress.png)

### Pdb

![08-pdb](screenshots/implementation/08-pdb.png)

### Task3 Api Info

![09-task3-api-info](screenshots/implementation/09-task3-api-info.png)

### No Helm Release

![10-no-helm-release](screenshots/implementation/10-no-helm-release.png)

### Network Policies

![11-network-policies](screenshots/implementation/11-network-policies.png)

### Baseline Git History

![12-baseline-git-history](screenshots/implementation/12-baseline-git-history.png)

## Argo CD and application UI

These captures include baseline-stage UI evidence; use the final CLI capture for the final release state.

### Argocd Overview

Argo CD UI captured during the lab baseline; not necessarily the final task5 revision.

![01-argocd-overview](screenshots/argocd-ui/01-argocd-overview.png)

### Argocd Resource Tree

Application resource hierarchy in Argo CD.

![02-argocd-resource-tree](screenshots/argocd-ui/02-argocd-resource-tree.png)

### Argocd Sync History

Argo CD synchronization history.

![07-argocd-sync-history](screenshots/argocd-ui/07-argocd-sync-history.png)

### Webapp Homepage

![08-webapp-homepage](screenshots/argocd-ui/08-webapp-homepage.png)

### Webapp Api Info

![09-webapp-api-info](screenshots/argocd-ui/09-webapp-api-info.png)

### Webapp Health

![10-webapp-health](screenshots/argocd-ui/10-webapp-health.png)

### Webapp Readiness

Endpoint capture from the UI evidence set; final successful task5 readiness is documented separately.

![11-webapp-readiness](screenshots/argocd-ui/11-webapp-readiness.png)

## Release, self-healing, rollback and drain

| GitOps commit | Change |
|---|---|
| e736820 | Task3 baseline |
| 1e00747 | AppProject and Application |
| 1efbda4 | task5 and /ready |
| 7276e38 | Docker Hub API repository |
| d0eefb9 | Revert release to task3 |
| 5e06789 | Reapply task5 |

The availability loop queried /api/info repeatedly, checked both database responses and printed the version or FAILED. Successful mixed-version responses were observed during the later rolling release; the full log was unavailable afterward.

```bash
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
kubectl rollout status deployment/webapp-api -n webapp-stack --timeout=600s
kubectl scale deployment webapp-api -n webapp-stack --replicas=5
kubectl get deployment webapp-api -n webapp-stack -w
```

Historical rollback commands (not to be rerun blindly on the final branch):

```bash
git revert 1efbda4 --no-edit
git push
git revert d0eefb9 --no-edit
git push
```

Node maintenance:

```bash
kubectl get pdb webapp-api -n webapp-stack
kubectl drain k3d-task3-server-0 --ignore-daemonsets --delete-emptydir-data --timeout=300s
kubectl uncordon k3d-task3-server-0
kubectl rollout status deployment/webapp-api -n webapp-stack --timeout=600s
```

### Baseline Availability

![01-baseline-availability](screenshots/verification/01-baseline-availability.png)

### Release Values Diff

![02-release-values-diff](screenshots/verification/02-release-values-diff.png)

### Rolling Update Transition

Observed successful responses from both versions during the visible transition; readiness gates new traffic.

![03-rolling-update-transition](screenshots/verification/03-rolling-update-transition.png)

### Rolling Update Completed

New task5 replicas became ready and old replicas terminated.

![04-rolling-update-completed](screenshots/verification/04-rolling-update-completed.png)

### Task5 Readiness

![05-task5-readiness](screenshots/verification/05-task5-readiness.png)

### Self Healing

Manual scale to five was reconciled back to two by Argo CD.

![06-self-healing](screenshots/verification/06-self-healing.png)

### Rollback Transition

Git revert triggered a rolling transition back to task3.

![07-rollback-transition](screenshots/verification/07-rollback-transition.png)

### Rollback Completed

Task3 served again; registry change was preserved.

![08-rollback-completed](screenshots/verification/08-rollback-completed.png)

### Node Drain

Drained server-0, avoiding the database storage node.

![09-node-drain](screenshots/verification/09-node-drain.png)

### Pdb During Drain

PDB allowed disruptions dropped to zero during eviction.

![10-pdb-during-drain](screenshots/verification/10-pdb-during-drain.png)

### Pod Rescheduling

Replacement API pod scheduled on another node.

![11-pod-rescheduling](screenshots/verification/11-pod-rescheduling.png)

### Node Uncordon

Restored scheduling on server-0.

![12-node-uncordon](screenshots/verification/12-node-uncordon.png)

### Final Verification

Final CLI evidence: all three nodes Ready, five application/database pods ready, Synced/Healthy, task5 and successful readiness.

![13-final-verification](screenshots/verification/13-final-verification.png)

## Troubleshooting and incident recovery

### Image Import Cluster Error

Initial image import encountered a cluster/runtime error. Images were subsequently imported into the intended k3d node; the API was ultimately moved to a registry.

![01-image-import-cluster-error](screenshots/troubleshooting/01-image-import-cluster-error.png)

### Image Pull Diagnostics

Inspected node image inventories and pull diagnostics. Local Docker images did not guarantee availability inside each k3d node.

![02-image-pull-diagnostics](screenshots/troubleshooting/02-image-pull-diagnostics.png)

### Host Resource Pressure

Host load was high while a separate kubeadm cluster was running. Stopped its kubelet and old CRI workloads without stopping Docker or deleting the cluster.

![03-host-resource-pressure](screenshots/troubleshooting/03-host-resource-pressure.png)

### Mysql Backup Recovery

Disabled automated reconciliation temporarily, scaled database workloads down, moved old data directories into a node-local backup and prepared clean directories.

![04-mysql-backup-recovery](screenshots/troubleshooting/04-mysql-backup-recovery.png)

### Mysql Initialization

Started the writer first, then readers; waited for readiness and restored automated sync. Old data was not restored or verified.

![05-mysql-initialization](screenshots/troubleshooting/05-mysql-initialization.png)

### Release Timeout

A request timed out during the earlier release attempt. Retained as evidence rather than claiming uninterrupted availability.

![06-release-timeout](screenshots/troubleshooting/06-release-timeout.png)

### Image Pull Backoff

New task5 pod could not pull the unqualified image. Published task3 and task5 to Docker Hub and changed the chart repository in commit 7276e38.

![07-image-pull-backoff](screenshots/troubleshooting/07-image-pull-backoff.png)

### Temporary Readiness Loss

During drain both API pods were briefly unready; subsequent rollout completed. DNS relocation coincided with the event but root cause was not proven.

![08-temporary-readiness-loss](screenshots/troubleshooting/08-temporary-readiness-loss.png)

### Additional Git and installation issues

- Initial Argo CD Helm installation encountered a Redis hook image-pull timeout. Retried with the pinned chart, IfNotPresent image pull policy and longer timeout.
- Git revert was blocked by local modifications to the dev values file. Inspected the diff, restored whitespace-only edits, and reverted the specific release commit to preserve the registry fix.
- The full availability log was not found at the expected temporary path. No request count or success percentage is claimed.

## Final validation

| Check | Result |
|---|---|
| Nodes | 3 Ready, all schedulable |
| API | 2 Ready replicas |
| MySQL | 1 writer + 2 readers Ready |
| Argo CD | Synced / Healthy |
| Version | task5 |
| Readiness | successful |
| PDB | minAvailable 1, allowed disruptions 1 |
| Self-healing | restored desired replica count |
| Git rollback | task3 restored, then task5 reapplied |
| Drain | completed, workloads recovered |
| Continuous zero downtime | not established |
| Historical data preservation | not verified |

## Limitations and next improvements

- Earlier request timeout and temporary readiness loss during drain are documented, not hidden.
- Static node-local storage is not highly available. Historical database messages and replication thread status were not independently verified after recovery.
- NetworkPolicies are configured; negative connectivity enforcement was not independently tested.
- Use redundant DNS/ingress, topology spreading and durable external storage for stronger availability; use managed secret delivery and persistent availability logs for production.
- Keep the cluster and live GitOps repository for the next session.

## Credits

Original assignment and architecture: [MLOps MENA Community](https://github.com/MLOpsMENACommunity/Kubernetes-Course-Tasks).
