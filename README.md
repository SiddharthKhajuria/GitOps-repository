# Kubernetes-CKA

This repository contains Kubernetes practice manifests for CKA preparation and uses Argo CD to demonstrate GitOps.

## Repository structure

```text
.
├── apps/
│   └── nginx/
│       └── application.yaml
├── manifests/
│   ├── nginx/
│   │   └── pod.yaml
│   └── replicaset/
│       └── replicaset.yaml
├── docs/
│   └── gitops-workflow.md
└── README.md
```

- `apps/` contains Argo CD `Application` resources that connect a Git repository path to a Kubernetes destination.
- `manifests/` contains Kubernetes resources, grouped by application or practice topic. `manifests/nginx/` currently contains the original standalone nginx Pod. `manifests/replicaset/` contains the separate ReplicaSet exercise.
- `docs/` contains explanations of the repository's GitOps workflow.

## Organizing and applying manifests

Keep the Kubernetes resource YAML for an application together in its directory under `manifests/`. The `nginx` directory currently contains a **Pod**, not a Deployment or Service. A Pod runs a workload directly; a Deployment manages Pods through ReplicaSets and supports declarative rollout and replacement. No conversion was made, so the existing Pod configuration and intent remain intact.

The ReplicaSet exercise is separate from the nginx Argo CD Application. Apply it manually when practicing ReplicaSets:

```bash
kubectl apply -f manifests/replicaset/
kubectl get replicasets
kubectl get pods --selector=type=frontend
```

## Deploying nginx with Argo CD

The Argo CD Application in `apps/nginx/application.yaml` watches this repository's `main` branch and the `manifests/nginx` path. Once Argo CD is installed and its Application CRD is available, create the Application:

```bash
kubectl apply -f apps/nginx/application.yaml
```

Argo CD compares the desired resources in Git with the live cluster and synchronizes them. Automated synchronization and self-healing are enabled; pruning is disabled, so resources removed from Git are not automatically deleted.

Check synchronization and workload status:

```bash
kubectl get application nginx -n argocd
kubectl describe application nginx -n argocd
kubectl get pods -n default
kubectl describe pod nginx -n default
```

The `kubectl get application` command requires Argo CD's Application CRD to be installed. For more detail on reconciliation, see [docs/gitops-workflow.md](docs/gitops-workflow.md).
