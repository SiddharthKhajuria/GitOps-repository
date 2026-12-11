# Kubernetes-CKA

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

Kyverno is installed by the Argo CD application in `apps/kyverno/application.yaml`:

```bash
kubectl apply -f apps/kyverno/application.yaml
kubectl get application kyverno -n argocd
kubectl get pods -n kyverno
```

The policies application in `apps/kyverno-policies/application.yaml` deploys admission rules from `manifests/policies/`. The included policy:

- Requires container images to use immutable SHA-256 digests.
- Allows images only from the `docker.io/siddharth10031997` Docker Hub repository.
- Requires a keyless Sigstore signature from GitHub Actions.
- Requires a signed CycloneDX SBOM attestation for every regular, init, and ephemeral container image.
- Requires a signed Trivy vulnerability-scan attestation.

These policies use the Kyverno 1.20 CEL APIs (`ValidatingPolicy` and `ImageValidatingPolicy`) and replace the removed legacy `ClusterPolicy` API.

The ReplicaSet exercise is separate and must be applied manually:

```bash
kubectl apply -f manifests/replicaset/
```
