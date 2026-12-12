# GitOps-repository

## Source of truth

This repository is configured with Argo CD Continuous Delivery (CD). It is the source of truth for the Kubernetes resources deployed to the cluster.

Changes to manifests committed to the `main` branch are automatically detected and synchronized by Argo CD. The live cluster should follow the desired state stored in this repository.

## Structure

- `apps/` — Argo CD `Application` resources
- `manifests/` — Kubernetes manifests
- `docs/` — GitOps documentation

## Argo CD configuration

The myapp application is configured in `apps/myapp/application.yaml` to track:

- Repository: this Git repository
- Branch: `main`
- Path: `manifests/myapp`

After deploying the Argo CD Application resource, Argo CD continuously reconciles the myapp manifest with the cluster:

```bash
kubectl apply -f apps/myapp/application.yaml
kubectl get application myapp -n argocd
kubectl get pods -n default
```

The myapp workload is a three-replicas Deployment and includes container resource requests and limits.

The ReplicaSet exercise is separate and must be applied manually:

```bash
kubectl apply -f manifests/replicaset/
```
