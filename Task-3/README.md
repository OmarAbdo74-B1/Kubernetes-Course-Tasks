# Task 3 — MySQL Replication, RBAC, Network Policies & Helm

**MLOps MENA Community | Kubernetes Course**

This task extends the Task 2 FastAPI guestbook with separate MySQL read and write endpoints, persistent storage, namespace-scoped developer access, network isolation and Helm-based lifecycle management.

## Architecture

The lab uses a k3d cluster with one server and two agents. FastAPI runs as a two-replica Deployment. MySQL runs as two StatefulSets: one writable source and two read replicas. Each database pod has its own dynamically provisioned 2Gi PVC using `local-path` and `ReadWriteOnce`. The read service distributes connections across the replicas; replication connections originate from the replicas toward the source. This is a read-scaling lab, not automatic database failover or highly available storage.

| Component | Configuration |
|---|---|
| Namespace | `webapp-stack` |
| Helm release / chart | `webapp` / `webapp-stack` |
| Application image | `webapp-api:task3` |
| Database image | `webapp-mysql:task3` |
| Application service | `webapp-api:80` → 8000 |
| Write / read services | `mysql-write:3306` / `mysql-read:3306` |
| StatefulSet discovery | `mysql-write-headless`, `mysql-read-headless` |
| Storage | Three independent 2Gi claims |
| Authentication | X.509 client certificate, `dev-user` |
| Configuration | ConfigMap and Secret |

## Implementation

- Separate read and write database hosts through `MYSQL_READ_HOST` and `MYSQL_WRITE_HOST`.
- Source/replica configuration through `MYSQL_ROLE`, replication credentials and pod identity.
- Namespace Role and RoleBinding for the developer, including workload scaling permissions.
- Six NetworkPolicies implementing default deny, application-to-database access, replica-to-source access, DNS and ingress-controller access.
- Helm templates for the Deployment, StatefulSets, five Services, ConfigMap, Secret, Ingress and six NetworkPolicies (17 resources).
- Existing resources adopted by Helm using `--take-ownership`, rather than deleting and recreating the database storage.

## Deployment

The following commands assume the lab cluster, namespace, developer RBAC, local images and chart manifests are already prepared. Run from the `webapp-stack` chart directory. Keep `values-local.yaml` private; it supplies database credentials.

```bash
helm lint . -f values-local.yaml
helm template webapp . -n webapp-stack -f values-local.yaml | kubectl apply --dry-run=server -f -
helm install webapp . -n webapp-stack -f values-local.yaml --take-ownership --wait --timeout 20m
```

The ownership flag was used for migration of existing lab resources. For a fresh deployment, omit it. Do not uninstall an adopted release casually; Helm now manages those resources.

## Validation evidence

### 1. Developer authentication and RBAC

The authenticated identity is `dev-user`, a member of `webapp-devs`. The screenshot confirms permission to create Deployments and read Secrets.

![RBAC](screenshots/01-rbac.png)

### 2. Helm installation and workloads

Revision 1 is deployed. Five pods are Running and Ready, both StatefulSets have their desired ready replicas, and five Services and six NetworkPolicies are present.

![Helm deployment](screenshots/02-helm-and-resources.png)

### 3. Application and database integration

The guestbook displays the task3 image, writable source and read-only replica.

![Application](screenshots/03-webapp-ui.png)

A new guestbook message was saved on `mysql-write-0`.

![Write confirmation](screenshots/04-write-confirmation.png)

The API subsequently returned the same message from `mysql-read-1`, demonstrating the read/write split and replicated data.

![Read response](screenshots/05-read-replica-response.png)

### 4. Helm upgrade and rollback

The application replica count was changed to three using Helm; revision 2 reports deployed.

```bash
helm upgrade webapp . -n webapp-stack -f values-local.yaml --set app.replicaCount=3
```

![Upgrade](screenshots/06-helm-upgrade.png)

The release was then rolled back to revision 1 successfully.

```bash
helm rollback webapp 1 -n webapp-stack
```

![Rollback](screenshots/07-helm-rollback.png)

## Network policy design

| Source | Destination | Port | Intended policy |
|---|---|---|---|
| FastAPI | MySQL source / replicas | TCP 3306 | Allow |
| MySQL replicas | MySQL source | TCP 3306 | Allow |
| Namespace pods | CoreDNS | UDP/TCP 53 | Allow |
| NGINX controller | FastAPI | TCP 8000 | Allow |
| Unapproved pods | MySQL | TCP 3306 | Deny |

Policies are configured; a negative connectivity test is still needed to demonstrate enforcement.

## Remaining verification

The supplied screenshots do not independently establish PVC binding, post-install replication thread status, rejected writes on replicas, denied node/PV permissions, negative network connectivity, ingress-controller routing, or actual replica counts after upgrade and rollback. The following checks can be captured to complete the evidence:

```bash
kubectl get pvc
kubectl auth can-i get nodes
kubectl auth can-i create persistentvolumes
kubectl get deploy webapp-api
helm history webapp
for pod in mysql-read-0 mysql-read-1; do
  kubectl exec "$pod" -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -u root -e "SHOW REPLICA STATUS\G"' | grep -E 'Replica_IO_Running:|Replica_SQL_Running:|Seconds_Behind_Source:'
done
kubectl exec mysql-read-0 -- sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -u root -e "CREATE DATABASE forbidden_test;"'
```

Expected: both replication threads running, read-only write rejected, three Bound PVCs and two application replicas after rollback. Verify unauthorized connectivity separately using a temporary unlabeled pod. The Ingress object exists, but the screenshots do not prove an NGINX controller is installed or routing traffic; the API was tested through port-forwarding.

## Differences from the original session design

| Original session | This implementation |
|---|---|
| Minikube + Calico | k3d / K3s lab networking |
| MySQL Deployments and shared static PVC | StatefulSets and independent dynamic PVCs |
| Cluster-scoped PV manager permission | Namespace developer permissions; dynamic provisioning handles PV creation |

These are deliberate deviations, not claims of literal compliance with the original task. The instructor should review them. Local-path storage is node-local and does not provide cross-node data failover.

## Repository notes

This documentation bundle contains the README and screenshot evidence. Merge it into the existing `Task-3` directory containing the actual manifests, RBAC files and Helm chart. Do not commit private keys, kubeconfig credentials, database backups or `values-local.yaml`. Kubernetes Secret base64 encoding is not encryption.
