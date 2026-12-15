# Screenshot evidence

Images are original captures, grouped by purpose. UI captures are from the baseline stage, not necessarily the final task5 release. The final CLI capture is authoritative for final state.

The release timeout and temporary readiness loss are retained; no blanket zero-downtime claim. Manifest-detail UI captures were omitted as a precaution.


## Implementation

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

## Argocd Ui

### Argocd Overview
![01-argocd-overview](screenshots/argocd-ui/01-argocd-overview.png)

### Argocd Resource Tree
![02-argocd-resource-tree](screenshots/argocd-ui/02-argocd-resource-tree.png)

### Argocd Sync History
![07-argocd-sync-history](screenshots/argocd-ui/07-argocd-sync-history.png)

### Webapp Homepage
![08-webapp-homepage](screenshots/argocd-ui/08-webapp-homepage.png)

### Webapp Api Info
![09-webapp-api-info](screenshots/argocd-ui/09-webapp-api-info.png)

### Webapp Health
![10-webapp-health](screenshots/argocd-ui/10-webapp-health.png)

### Webapp Readiness
![11-webapp-readiness](screenshots/argocd-ui/11-webapp-readiness.png)

## Verification

### Baseline Availability
![01-baseline-availability](screenshots/verification/01-baseline-availability.png)

### Release Values Diff
![02-release-values-diff](screenshots/verification/02-release-values-diff.png)

### Rolling Update Transition
![03-rolling-update-transition](screenshots/verification/03-rolling-update-transition.png)

### Rolling Update Completed
![04-rolling-update-completed](screenshots/verification/04-rolling-update-completed.png)

### Task5 Readiness
![05-task5-readiness](screenshots/verification/05-task5-readiness.png)

### Self Healing
![06-self-healing](screenshots/verification/06-self-healing.png)

### Rollback Transition
![07-rollback-transition](screenshots/verification/07-rollback-transition.png)

### Rollback Completed
![08-rollback-completed](screenshots/verification/08-rollback-completed.png)

### Node Drain
![09-node-drain](screenshots/verification/09-node-drain.png)

### Pdb During Drain
![10-pdb-during-drain](screenshots/verification/10-pdb-during-drain.png)

### Pod Rescheduling
![11-pod-rescheduling](screenshots/verification/11-pod-rescheduling.png)

### Node Uncordon
![12-node-uncordon](screenshots/verification/12-node-uncordon.png)

### Final Verification
![13-final-verification](screenshots/verification/13-final-verification.png)

## Troubleshooting

### Image Import Cluster Error
![01-image-import-cluster-error](screenshots/troubleshooting/01-image-import-cluster-error.png)

### Image Pull Diagnostics
![02-image-pull-diagnostics](screenshots/troubleshooting/02-image-pull-diagnostics.png)

### Host Resource Pressure
![03-host-resource-pressure](screenshots/troubleshooting/03-host-resource-pressure.png)

### Mysql Backup Recovery
![04-mysql-backup-recovery](screenshots/troubleshooting/04-mysql-backup-recovery.png)

### Mysql Initialization
![05-mysql-initialization](screenshots/troubleshooting/05-mysql-initialization.png)

### Release Timeout
![06-release-timeout](screenshots/troubleshooting/06-release-timeout.png)

### Image Pull Backoff
![07-image-pull-backoff](screenshots/troubleshooting/07-image-pull-backoff.png)

### Temporary Readiness Loss
![08-temporary-readiness-loss](screenshots/troubleshooting/08-temporary-readiness-loss.png)
