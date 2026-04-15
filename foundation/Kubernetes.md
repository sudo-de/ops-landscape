# Kubernetes

> The operating system for the cloud. Kubernetes runs your containers, heals them when they crash, scales them when traffic spikes, and rolls out updates without downtime.

---

## Why Kubernetes

- Self-healing — crashed pods restart automatically
- Scaling — scale to zero or to thousands with one command
- Rolling updates — zero-downtime deployments built in
- Service discovery — containers find each other by name, not IP
- The standard — every major cloud has a managed k8s offering (EKS, GKE, AKS)

---

## Beginner

### Core concepts

```
Pod             — smallest deployable unit; one or more containers that share network + storage
Deployment      — manages a set of identical pods; handles rolling updates
Service         — stable network endpoint for a set of pods
Namespace       — virtual cluster; isolate teams or environments
ConfigMap       — non-sensitive configuration data
Secret          — sensitive data (passwords, tokens) — base64 encoded
Ingress         — HTTP routing from outside the cluster to services
Node            — a VM or physical machine in the cluster
```

### Local cluster setup

```bash
# Option 1: kind (Kubernetes in Docker)
brew install kind
kind create cluster --name dev
kubectl cluster-info --context kind-dev

# Option 2: minikube
brew install minikube
minikube start
minikube dashboard

# Option 3: k3d (lightweight)
brew install k3d
k3d cluster create dev
```

### kubectl basics

```bash
# Context and cluster
kubectl config get-contexts          # list clusters
kubectl config use-context kind-dev  # switch cluster
kubectl cluster-info

# Namespaces
kubectl get namespaces
kubectl create namespace myapp
kubectl config set-context --current --namespace=myapp

# Core resources
kubectl get pods                     # list pods
kubectl get pods -A                  # all namespaces
kubectl get deployments
kubectl get services
kubectl get all                      # everything in current namespace

# Describe and debug
kubectl describe pod <name>
kubectl logs <pod-name>
kubectl logs <pod-name> -f           # follow
kubectl logs <pod-name> -c <container>  # specific container
kubectl exec -it <pod-name> -- bash  # shell into pod
kubectl port-forward pod/<name> 8080:80  # local access
```

### Your first deployment

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: nginx:1.25
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: myapp
  namespace: myapp
spec:
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

```bash
kubectl apply -f deployment.yaml
kubectl get pods -w                  # watch pods come up
kubectl rollout status deployment/myapp
```

### ConfigMaps and Secrets

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-config
data:
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
---
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: myapp-secrets
type: Opaque
stringData:
  DATABASE_PASSWORD: "supersecret"
  API_KEY: "abc123"
```

```yaml
# Reference in deployment
env:
  - name: LOG_LEVEL
    valueFrom:
      configMapKeyRef:
        name: myapp-config
        key: LOG_LEVEL
  - name: DB_PASS
    valueFrom:
      secretKeyRef:
        name: myapp-secrets
        key: DATABASE_PASSWORD
```

### Helm — package manager

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

helm install my-postgres bitnami/postgresql \
  --set auth.password=mysecret \
  --namespace myapp

helm list                            # installed releases
helm upgrade my-postgres bitnami/postgresql --set replicas=2
helm rollback my-postgres 1
helm uninstall my-postgres
```

### Project — beginner

Deploy a full app to a local Kubernetes cluster:
1. Deploy the app (your Docker image from Docker.md)
2. Deploy Postgres using Helm
3. Connect app to Postgres via Secret
4. Expose app via a NodePort Service
5. Roll out an update (change image tag) with zero downtime
6. Roll it back

---

## Advanced

### RBAC

```yaml
# role.yaml — what can be done
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: myapp
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
# rolebinding.yaml — who can do it
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: myapp
subjects:
  - kind: ServiceAccount
    name: myapp-sa
    namespace: myapp
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### Auto-scaling

```yaml
# Horizontal Pod Autoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

### Pod Disruption Budgets

```yaml
# Ensure at least 2 pods are always available during disruptions
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: myapp-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: myapp
```

### Liveness and readiness probes

```yaml
containers:
  - name: myapp
    image: myapp:latest
    livenessProbe:          # restart if unhealthy
      httpGet:
        path: /health
        port: 3000
      initialDelaySeconds: 10
      periodSeconds: 10
      failureThreshold: 3
    readinessProbe:         # stop sending traffic if not ready
      httpGet:
        path: /ready
        port: 3000
      initialDelaySeconds: 5
      periodSeconds: 5
```

### StatefulSets — for databases

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16
          volumeMounts:
            - name: pgdata
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: pgdata
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
```

### Network policies

```yaml
# Only allow traffic from the app namespace to postgres
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-netpol
  namespace: data
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: myapp
      ports:
        - protocol: TCP
          port: 5432
```

### Project — advanced

Production-ready Kubernetes setup:
1. RBAC — create a service account with least-privilege roles
2. HPA — auto-scale on CPU and custom metrics
3. PDB — ensure high availability during node drains
4. Network policies — block all traffic except necessary paths
5. Pod security standards — enforce `restricted` profile
6. Resource quotas per namespace
7. Deploy with Helm chart you write yourself

---

## Pro

### Custom Resource Definitions

```yaml
# Define a custom resource
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.mycompany.io
spec:
  group: mycompany.io
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                engine:
                  type: string
                size:
                  type: string
  scope: Namespaced
  names:
    plural: databases
    singular: database
    kind: Database
```

### Operators

```bash
# Scaffold an operator with operator-sdk
operator-sdk init --domain mycompany.io --repo github.com/org/db-operator
operator-sdk create api --group mycompany --version v1 --kind Database --resource --controller

# Reconcile loop — the heart of an operator
func (r *DatabaseReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // 1. Fetch the Database resource
    // 2. Compare desired state vs actual state
    // 3. Create/update/delete resources to match desired state
    // 4. Return and requeue if needed
}
```

### Admission webhooks

```bash
# Mutating webhook — modify resources on the way in
# Validating webhook — reject invalid resources

# Use Kyverno for policy-as-code without writing Go
kubectl apply -f https://github.com/kyverno/kyverno/releases/latest/download/install.yaml

# Policy: require all images to be from approved registry
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-approved-registry
spec:
  validationFailureAction: Enforce
  rules:
    - name: check-registry
      match:
        resources:
          kinds: [Pod]
      validate:
        message: "Images must come from ghcr.io"
        pattern:
          spec:
            containers:
              - image: "ghcr.io/*"
```

### Multi-cluster with ArgoCD ApplicationSets

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: myapp-all-clusters
spec:
  generators:
    - clusters: {}           # target all registered clusters
  template:
    metadata:
      name: "{{name}}-myapp"
    spec:
      project: default
      source:
        repoURL: https://github.com/org/gitops-repo
        targetRevision: HEAD
        path: apps/myapp
      destination:
        server: "{{server}}"
        namespace: myapp
```

### etcd operations

```bash
# etcd is k8s's database — treat it like a database
etcdctl snapshot save backup.db
etcdctl snapshot restore backup.db

# Inspect etcd directly (careful in production)
etcdctl get /registry/deployments/myapp/myapp --prefix
```

### Project — pro

Build a Kubernetes operator that manages a "WebApp" CRD:
1. CRD defines: image, replicas, domain, TLS (bool)
2. Operator creates: Deployment, Service, Ingress, CertManager Certificate
3. Operator reconciles if any resource is manually deleted
4. Admission webhook validates image comes from approved registry
5. Metrics exposed on `/metrics` and scraped by Prometheus
6. E2E tests using `envtest`

---

## Cheat sheet

```bash
# Debug
kubectl describe pod <name>
kubectl logs <name> --previous           # logs from crashed container
kubectl events --field-selector involvedObject.name=<pod>
kubectl top pods                         # CPU/mem usage

# Edit live
kubectl edit deployment myapp
kubectl set image deployment/myapp myapp=myapp:2.0
kubectl scale deployment myapp --replicas=5

# Rollouts
kubectl rollout status deployment/myapp
kubectl rollout history deployment/myapp
kubectl rollout undo deployment/myapp
kubectl rollout undo deployment/myapp --to-revision=2

# Cleanup
kubectl delete pod <name> --force --grace-period=0
kubectl drain node <name> --ignore-daemonsets --delete-emptydir-data
kubectl cordon node <name>               # stop scheduling on node
kubectl uncordon node <name>
```

---

## Resources

| Resource | Type | Level |
|---|---|---|
| [Kubernetes docs](https://kubernetes.io/docs) | Official | All |
| [KillerCoda](https://killercoda.com/kubernetes) | Interactive | Beginner |
| [KodeKloud](https://kodekloud.com) | Course | Beginner–Advanced |
| [Kubernetes the Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) | Project | Advanced |
| [Operator SDK](https://sdk.operatorframework.io) | Tool | Pro |
| [Kyverno](https://kyverno.io) | Tool | Advanced–Pro |

## Certifications

- **CKA** — Certified Kubernetes Administrator (target after Phase 2)
- **CKAD** — Certified Kubernetes Application Developer (developer focus)
- **CKS** — Certified Kubernetes Security Specialist (target after Phase 4)
