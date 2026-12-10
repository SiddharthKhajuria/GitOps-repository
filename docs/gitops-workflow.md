# GitOps workflow

GitOps keeps the desired state of an application in a version-controlled Git repository. In this repository, `apps/nginx/application.yaml` tells Argo CD where to find the nginx manifest and where to apply it.

## Reconciliation cycle

1. **Declare desired state:** Kubernetes YAML is committed under `manifests/`. The nginx path currently declares the original standalone Pod.
2. **Observe Git:** Argo CD monitors the configured repository, branch (`main`), and path (`manifests/nginx`). It periodically checks for changes and can also refresh after a repository update.
3. **Compare desired and live state:** Argo CD renders the manifests from Git and compares them with the resources in the destination cluster and namespace.
4. **Synchronize:** Automated synchronization applies detected changes to the cluster.
5. **Heal drift:** With `selfHeal: true`, Argo CD restores the Git-defined state if the live resource is changed outside Git.
6. **Handle removals conservatively:** `prune: false` means Argo CD does not automatically delete a managed resource just because its manifest was removed from Git. Review and remove such resources deliberately.

## Deploy and inspect

After Argo CD is installed and the `argocd` namespace and Application CRD exist, apply the Application manifest:

```bash
kubectl apply -f apps/nginx/application.yaml
```

Inspect the Application's sync and health status, then inspect the Pod:

```bash
kubectl get application nginx -n argocd
kubectl describe application nginx -n argocd
kubectl get pods -n default
kubectl describe pod nginx -n default
```

A healthy GitOps loop is not a one-time deployment command: Argo CD continues comparing Git's desired state with the cluster and reconciling changes according to the Application's sync policy. This repository change configures that workflow but does not install Argo CD or deploy resources to a cluster.
