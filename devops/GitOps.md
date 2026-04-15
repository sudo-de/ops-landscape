# GitOps

> Git is the source of truth for everything — app code, config, and infrastructure. Changes happen via pull requests, not `kubectl apply` from a laptop.

---

## The four principles

```
1. Declarative    — desired state described declaratively (YAML, HCL)
2. Versioned      — entire desired state stored in Git
3. Pulled         — software agents pull from Git (not pushed to)
4. Reconciled     — agents continuously reconcile actual vs desired state
```

## ArgoCD — beginner

```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Access UI
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Login
argocd login localhost:8080
argocd account update-password
```

```yaml
# Application — tells ArgoCD what to deploy where
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/gitops-repo
    targetRevision: HEAD
    path: apps/myapp
  destination:
    server: https://kubernetes.default.svc
    namespace: myapp
  syncPolicy:
    automated:
      prune: true      # delete resources removed from Git
      selfHeal: true   # revert manual changes to cluster
```

## Advanced — multi-environment promotion

```
gitops-repo/
├── apps/
│   └── myapp/
│       ├── base/           # common manifests
│       └── overlays/
│           ├── dev/        # dev-specific patches
│           ├── staging/
│           └── prod/
└── clusters/
    ├── dev/
    ├── staging/
    └── prod/

Promotion flow:
1. PR merged → CI builds image, tags with SHA
2. CI opens PR to gitops-repo updating dev/image.yaml
3. ArgoCD detects change, syncs dev cluster
4. Smoke tests pass → PR opened to staging overlay
5. Manual approval → PR to prod overlay
6. ArgoCD syncs prod
```

## App of Apps pattern

```yaml
# One "parent" app manages all other apps
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cluster-apps
spec:
  source:
    path: cluster-apps/   # directory of Application manifests
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## Resources

| Resource | Level |
|---|---|
| [ArgoCD docs](https://argo-cd.readthedocs.io) | All |
| [Flux docs](https://fluxcd.io/flux/) | All |
| [GitOps principles](https://opengitops.dev) | Conceptual |
