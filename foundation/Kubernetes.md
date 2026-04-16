# ☸️ Kubernetes — Complete Guide: Beginner → Advanced → Professional

> **The operating system for the cloud.**  
> Kubernetes runs your containers, heals them when they crash, scales them when traffic spikes,  
> and rolls out updates without downtime. Every major cloud runs it. Every serious ops team uses it.

---

## 📖 Table of Contents

- [Why Kubernetes Matters](#-why-kubernetes-matters)
- [How to Think About Kubernetes](#-how-to-think-about-kubernetes)
- [The Foundation](#-the-foundation)
  - [Core Concepts — The Vocabulary](#1-core-concepts--the-vocabulary)
  - [Local Cluster Setup](#2-local-cluster-setup)
  - [kubectl — The Command Line Tool](#3-kubectl--the-command-line-tool)
  - [Your First Deployment](#4-your-first-deployment)
  - [Services — Stable Network Endpoints](#5-services--stable-network-endpoints)
  - [ConfigMaps and Secrets](#6-configmaps-and-secrets)
  - [Ingress — External HTTP Routing](#7-ingress--external-http-routing)
  - [Helm — The Package Manager](#8-helm--the-package-manager)
  - [Beginner Project](#-beginner-project)
- [The Operator Level](#-the-operator-level)
  - [RBAC — Access Control](#1-rbac--access-control)
  - [Probes — Health Monitoring](#2-probes--health-monitoring)
  - [Auto-scaling](#3-auto-scaling)
  - [Pod Disruption Budgets](#4-pod-disruption-budgets)
  - [StatefulSets — For Databases](#5-statefulsets--for-databases)
  - [Persistent Volumes](#6-persistent-volumes)
  - [Network Policies](#7-network-policies)
  - [Resource Management](#8-resource-management)
  - [Advanced Project](#-advanced-project)
- [The Internals Level](#-the-internals-level)
  - [Custom Resource Definitions](#1-custom-resource-definitions)
  - [Operators — Automate Everything](#2-operators--automate-everything)
  - [Admission Webhooks and Kyverno](#3-admission-webhooks-and-kyverno)
  - [GitOps with ArgoCD](#4-gitops-with-argocd)
  - [Multi-Cluster with ApplicationSets](#5-multi-cluster-with-applicationsets)
  - [etcd — The Brain of Kubernetes](#6-etcd--the-brain-of-kubernetes)
  - [Professional Project](#-professional-project)
- [Debugging Playbook](#-debugging-playbook)
- [Common Mistakes and How to Avoid Them](#-common-mistakes-and-how-to-avoid-them)
- [Quick Reference Cheatsheet](#-quick-reference-cheatsheet)
- [Resources and Certifications](#-resources-and-certifications)

---

## 🌍 Why Kubernetes Matters

| Without Kubernetes | With Kubernetes |
|-------------------|----------------|
| Container crashes → app is down until someone notices | Self-healing — crashed pods restart automatically |
| Traffic spike → manual server provisioning (takes hours) | HPA scales pods up in seconds |
| Deploy new version → downtime | Rolling updates — zero downtime built in |
| "Which IP is the database on?" changes constantly | Service discovery — find services by name, not IP |
| Different config per environment — manual and error-prone | ConfigMaps and Secrets — config as code |
| One server dies → outage | Pods reschedule to healthy nodes automatically |

> **The core idea:** You tell Kubernetes what you want ("3 replicas of this app, always running"). Kubernetes makes it happen and keeps it that way — forever. You describe desired state. Kubernetes enforces it.

---

## 🧠 How to Think About Kubernetes

### The desired state model

This is the most important concept in all of Kubernetes:

```
You:         "I want 3 replicas of myapp running at all times"
             kubectl apply -f deployment.yaml

Kubernetes:  Checks: "How many are running right now?"
             → 0 running. Creates 3 pods.

10 minutes later, one pod crashes.
Kubernetes:  Checks: "How many are running right now?"
             → 2 running. Desired: 3. Creates 1 new pod.

You scale down: "I want 1 replica"
Kubernetes:  Checks: "3 running. Desired: 1. Deletes 2 pods."
```

You never say "start a container". You say "here is my desired state" and Kubernetes reconciles reality to match it — continuously, automatically, forever.

### The architecture

```
┌─────────────────────────────────────────────────────┐
│                  Control Plane                       │
│                                                      │
│  API Server   ─── etcd (the database)               │
│  Scheduler    ─── decides which node runs which pod  │
│  Controller   ─── reconciles desired vs actual state │
│  Manager                                             │
└─────────────────────────────────────────────────────┘
           │               │               │
           ▼               ▼               ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │  Node 1  │    │  Node 2  │    │  Node 3  │
    │          │    │          │    │          │
    │ kubelet  │    │ kubelet  │    │ kubelet  │
    │ kube-    │    │ kube-    │    │ kube-    │
    │ proxy    │    │ proxy    │    │ proxy    │
    │          │    │          │    │          │
    │ Pod Pod  │    │ Pod Pod  │    │ Pod      │
    └──────────┘    └──────────┘    └──────────┘

Control Plane = the brain (you never run workloads here)
Nodes = the workers (where your pods actually run)
kubelet = agent on each node — talks to API server, runs pods
kube-proxy = handles networking rules on each node
```

### Everything is YAML

Kubernetes is configured entirely through YAML files that describe resources. You apply them with `kubectl apply -f`. This is infrastructure as code — your entire cluster state can live in a Git repo.

---

## 🟢 The Foundation

---

### 1. Core Concepts — The Vocabulary

Before running any command, understand what these words mean:

| Concept | What it is | Analogy |
|---------|-----------|---------|
| **Pod** | Smallest deployable unit — one or more containers sharing network + storage | A single worker with their tools |
| **Deployment** | Manages a set of identical pods, handles rolling updates and scaling | A team manager who ensures N workers are always present |
| **Service** | Stable network endpoint for a set of pods — the IP never changes | A phone number that always reaches the right department |
| **Namespace** | Virtual cluster — isolate teams or environments | A floor in an office building |
| **ConfigMap** | Non-sensitive config data (env vars, config files) | An environment-specific settings file |
| **Secret** | Sensitive data (passwords, tokens, keys) — base64 encoded | A sealed envelope — encoded, not encrypted |
| **Ingress** | HTTP routing from outside the cluster to services | The reception desk that directs visitors |
| **Node** | A VM or physical machine in the cluster | An actual server |
| **PersistentVolume** | Storage that survives pod restarts | A hard drive attached to the cluster |
| **StatefulSet** | Like a Deployment but pods have stable identity + storage | For databases and stateful apps |
| **DaemonSet** | Run one pod on every node | Monitoring agents, log shippers |
| **Job / CronJob** | Run a task once or on a schedule | A one-time or recurring batch job |

> The most confusing one: **Pods are temporary**. They get created and destroyed constantly. A Pod's IP address changes every time it restarts. This is why you NEVER connect directly to a Pod IP — you connect to a **Service**, which always has a stable DNS name.

---

### 2. Local Cluster Setup

```bash
# ── Option 1: kind (Kubernetes in Docker) — recommended ──────────────────────
# Runs a real Kubernetes cluster inside Docker containers
# Fastest to start, closest to real k8s

brew install kind          # macOS
# OR
apt-get install kind       # Linux (or download binary from kind.sigs.k8s.io)

kind create cluster --name dev
kubectl cluster-info --context kind-dev
kind get clusters          # list clusters
kind delete cluster --name dev  # delete cluster

# Create a multi-node cluster (more realistic)
cat > kind-config.yaml << 'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF
kind create cluster --name dev --config kind-config.yaml

# ── Option 2: minikube ────────────────────────────────────────────────────────
brew install minikube
minikube start                          # start cluster
minikube start --cpus=4 --memory=8g    # with more resources
minikube status                        # check status
minikube dashboard                     # open web UI
minikube stop                          # stop (keeps data)
minikube delete                        # delete cluster

# ── Option 3: k3d (lightweight k3s in Docker) ────────────────────────────────
brew install k3d
k3d cluster create dev
k3d cluster list
k3d cluster delete dev

# ── Verify kubectl is connected ───────────────────────────────────────────────
kubectl cluster-info
kubectl get nodes
# NAME                STATUS   ROLES           AGE   VERSION
# dev-control-plane   Ready    control-plane   1m    v1.29.0
# dev-worker          Ready    <none>          1m    v1.29.0
```

---

### 3. kubectl — The Command Line Tool

`kubectl` is your primary interface to Kubernetes. Learn it deeply.

```bash
# ── Contexts — which cluster am I talking to? ─────────────────────────────────
kubectl config get-contexts            # list all clusters/contexts
kubectl config current-context         # which one am I using right now?
kubectl config use-context kind-dev    # switch to a different cluster
kubectl config use-context prod-eks    # switch to production (careful!)

# Pro tip: use kubectx for faster context switching
brew install kubectx
kubectx                                # list contexts
kubectx kind-dev                       # switch context
kubens myapp                           # switch default namespace

# ── Namespaces ────────────────────────────────────────────────────────────────
kubectl get namespaces                 # list namespaces
kubectl create namespace myapp         # create a namespace
kubectl delete namespace myapp         # delete namespace + everything in it!

# Set default namespace for current context (so you don't type -n myapp every time)
kubectl config set-context --current --namespace=myapp

# ── The essential get commands ────────────────────────────────────────────────
kubectl get pods                       # pods in current namespace
kubectl get pods -n myapp              # pods in specific namespace
kubectl get pods -A                    # pods in ALL namespaces
kubectl get pods -o wide               # extra info: node, IP
kubectl get pods -w                    # watch for changes (live)
kubectl get pods -l app=myapp          # filter by label

kubectl get deployments
kubectl get services
kubectl get configmaps
kubectl get secrets
kubectl get ingress
kubectl get all                        # everything in current namespace
kubectl get all -A                     # everything in all namespaces

# ── Describe — the most useful debugging command ──────────────────────────────
kubectl describe pod myapp-abc123      # full details + events
kubectl describe deployment myapp      # deployment details
kubectl describe service myapp         # service details
# The Events section at the bottom of describe is where errors show up

# ── Logs ──────────────────────────────────────────────────────────────────────
kubectl logs myapp-abc123              # logs from pod
kubectl logs myapp-abc123 -f           # follow logs live
kubectl logs myapp-abc123 --tail=100   # last 100 lines
kubectl logs myapp-abc123 --since=1h   # logs from last hour
kubectl logs myapp-abc123 --previous   # logs from PREVIOUS container (after crash)
kubectl logs myapp-abc123 -c myapp     # specific container (multi-container pod)

# ── Exec — shell into a running pod ───────────────────────────────────────────
kubectl exec -it myapp-abc123 -- bash  # bash shell
kubectl exec -it myapp-abc123 -- sh    # sh shell (if no bash)
kubectl exec myapp-abc123 -- env       # run one command
kubectl exec myapp-abc123 -- cat /etc/nginx/nginx.conf  # read a file

# ── Port-forward — access a pod or service locally ────────────────────────────
kubectl port-forward pod/myapp-abc123 8080:80    # localhost:8080 -> pod:80
kubectl port-forward service/myapp 8080:80       # localhost:8080 -> service:80
kubectl port-forward deployment/myapp 8080:80    # localhost:8080 -> deployment:80
# Now visit http://localhost:8080 — it tunnels to the cluster

# ── Apply and delete ──────────────────────────────────────────────────────────
kubectl apply -f deployment.yaml       # create or update resource
kubectl apply -f ./k8s/               # apply all YAMLs in a directory
kubectl delete -f deployment.yaml     # delete resources defined in file
kubectl delete pod myapp-abc123        # delete specific pod (it will restart!)
kubectl delete pod myapp-abc123 --force --grace-period=0  # force delete (stuck pod)
```

---

### 4. Your First Deployment

A Deployment is the standard way to run stateless applications in Kubernetes.

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: myapp
  labels:
    app: myapp
    version: "1.0"
spec:
  # How many pod replicas to run
  replicas: 3

  # How to find which pods this deployment manages
  selector:
    matchLabels:
      app: myapp

  # Rolling update strategy — how to update without downtime
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1           # allow 1 extra pod during update (so 4 pods temporarily)
      maxUnavailable: 0     # never reduce below desired count during update (zero downtime)

  # The pod template — what each pod looks like
  template:
    metadata:
      labels:
        app: myapp          # MUST match selector.matchLabels above
    spec:
      containers:
        - name: myapp
          image: nginx:1.25.4    # always pin exact version!

          ports:
            - containerPort: 80
              name: http

          # Resource requests and limits — ALWAYS set these
          # requests = what the pod needs (used for scheduling)
          # limits = maximum allowed (enforced by kernel)
          resources:
            requests:
              cpu: "100m"       # 100 millicores = 0.1 CPU core
              memory: "128Mi"   # 128 mebibytes
            limits:
              cpu: "500m"       # 0.5 CPU core maximum
              memory: "256Mi"   # 256Mi maximum

          # Environment variables
          env:
            - name: NODE_ENV
              value: "production"

      # Terminate gracefully — wait for in-flight requests to finish
      terminationGracePeriodSeconds: 30
```

```bash
# Apply the deployment
kubectl apply -f deployment.yaml

# Watch pods come up
kubectl get pods -w
# NAME                     READY   STATUS    RESTARTS   AGE
# myapp-7d9f8b6c5-abc12    0/1     Pending   0          2s
# myapp-7d9f8b6c5-abc12    0/1     Running   0          3s
# myapp-7d9f8b6c5-abc12    1/1     Running   0          5s

# Check rollout status
kubectl rollout status deployment/myapp

# Update the image (rolling update — zero downtime)
kubectl set image deployment/myapp myapp=nginx:1.26.0

# Watch the rolling update
kubectl rollout status deployment/myapp
# Waiting for deployment "myapp" rollout to finish: 1 out of 3 new replicas have been updated...

# Check rollout history
kubectl rollout history deployment/myapp

# Roll back to previous version
kubectl rollout undo deployment/myapp

# Roll back to a specific revision
kubectl rollout undo deployment/myapp --to-revision=2

# Scale manually
kubectl scale deployment myapp --replicas=5
```

---

### 5. Services — Stable Network Endpoints

Pods get new IP addresses every time they restart. Services provide a stable DNS name and IP that never changes.

```yaml
# service.yaml

# ── ClusterIP (default) — internal only ──────────────────────────────────────
apiVersion: v1
kind: Service
metadata:
  name: myapp
  namespace: myapp
spec:
  selector:
    app: myapp            # routes to pods with this label
  ports:
    - name: http
      port: 80            # service port (what callers use)
      targetPort: 80      # pod port (what the container listens on)
  type: ClusterIP         # only accessible inside the cluster
# DNS: myapp.myapp.svc.cluster.local (or just "myapp" from same namespace)

---
# ── NodePort — expose on every node's IP ──────────────────────────────────────
apiVersion: v1
kind: Service
metadata:
  name: myapp-nodeport
spec:
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080     # accessible at <any-node-ip>:30080
  type: NodePort
# Use for: local development, testing. NOT for production.

---
# ── LoadBalancer — provision a cloud load balancer ────────────────────────────
apiVersion: v1
kind: Service
metadata:
  name: myapp-lb
spec:
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
  type: LoadBalancer
# Cloud creates an external IP/LB automatically
# Use for: production with a single service. For multiple services, use Ingress instead.
```

> How DNS works inside Kubernetes: every Service gets a DNS name automatically.
> From any pod in the same namespace: `http://myapp` works.
> From a different namespace: `http://myapp.myapp.svc.cluster.local` works.
> You never hard-code IP addresses — always use service names.

---

### 6. ConfigMaps and Secrets

```yaml
# configmap.yaml
# Non-sensitive configuration — safe to commit to Git
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-config
  namespace: myapp
data:
  # Simple key-value pairs
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
  APP_ENV: "production"

  # Whole config files
  nginx.conf: |
    server {
      listen 80;
      location / {
        proxy_pass http://localhost:3000;
      }
    }

---
# secret.yaml
# Sensitive data — do NOT commit plaintext secrets to Git!
# Use: Sealed Secrets, External Secrets Operator, or Vault in production
apiVersion: v1
kind: Secret
metadata:
  name: myapp-secrets
  namespace: myapp
type: Opaque
# stringData: plaintext (kubectl encodes to base64 automatically)
stringData:
  DATABASE_PASSWORD: "supersecret123"
  API_KEY: "sk-abc123def456"
  JWT_SECRET: "my-256-bit-secret-key"

# OR base64 encode manually:
# data:
#   DATABASE_PASSWORD: c3VwZXJzZWNyZXQxMjM=   (echo -n "supersecret123" | base64)
```

```yaml
# Using ConfigMaps and Secrets in a Deployment
spec:
  containers:
    - name: myapp
      image: myapp:1.0

      env:
        # From ConfigMap
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: myapp-config
              key: LOG_LEVEL

        # From Secret
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: myapp-secrets
              key: DATABASE_PASSWORD

      # Mount ALL values from ConfigMap as environment variables at once
      envFrom:
        - configMapRef:
            name: myapp-config
        - secretRef:
            name: myapp-secrets

      # Mount a config file from ConfigMap
      volumeMounts:
        - name: nginx-config
          mountPath: /etc/nginx/conf.d/
          readOnly: true

  volumes:
    - name: nginx-config
      configMap:
        name: myapp-config
        items:
          - key: nginx.conf
            path: default.conf
```

```bash
# Create from command line
kubectl create configmap myapp-config --from-literal=LOG_LEVEL=info
kubectl create secret generic myapp-secrets --from-literal=DB_PASSWORD=supersecret

# View (secrets are base64 encoded — not encrypted!)
kubectl get secret myapp-secrets -o jsonpath='{.data.DATABASE_PASSWORD}' | base64 --decode
```

---

### 7. Ingress — External HTTP Routing

An Ingress routes external HTTP/HTTPS traffic to the right Service based on hostname and path.

```yaml
# ingress.yaml
# Requires an Ingress Controller (nginx-ingress, traefik, etc.) installed in cluster

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  namespace: myapp
  annotations:
    # nginx-specific annotations
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    # TLS certificate from cert-manager (Let's Encrypt)
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx       # which ingress controller to use

  # TLS termination
  tls:
    - hosts:
        - myapp.example.com
        - api.example.com
      secretName: myapp-tls     # cert-manager creates this Secret automatically

  rules:
    # Route myapp.example.com/* to the frontend service
    - host: myapp.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80

    # Route api.example.com/* to the backend API service
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 3000
```

```bash
# Install nginx ingress controller (for kind/minikube)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Install cert-manager (for automatic TLS from Let's Encrypt)
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml

# Check ingress
kubectl get ingress -A
kubectl describe ingress myapp-ingress
```

---

### 8. Helm — The Package Manager

Helm is the package manager for Kubernetes. Instead of writing raw YAML for common infrastructure (postgres, redis, nginx), you install a Helm chart with one command.

```bash
# Add chart repositories
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add cert-manager https://charts.jetstack.io
helm repo update                       # refresh index

# Search for charts
helm search repo postgres
helm search hub redis                  # search Artifact Hub (all public charts)

# Install a chart
helm install my-postgres bitnami/postgresql \
  --namespace myapp \
  --create-namespace \
  --set auth.postgresPassword=mysecret \
  --set primary.persistence.size=20Gi

# Install with a values file (better than --set for many options)
helm install my-postgres bitnami/postgresql \
  --namespace myapp \
  --values postgres-values.yaml

# See what will be installed (dry run)
helm install my-postgres bitnami/postgresql --dry-run --debug

# List installed releases
helm list                              # current namespace
helm list -A                           # all namespaces

# Upgrade a release
helm upgrade my-postgres bitnami/postgresql \
  --set auth.postgresPassword=mysecret \
  --set primary.replicaCount=2

# Check upgrade before applying
helm upgrade my-postgres bitnami/postgresql --dry-run

# Rollback
helm rollback my-postgres 1            # roll back to revision 1
helm history my-postgres               # see all revisions

# Get values of installed release
helm get values my-postgres

# Uninstall
helm uninstall my-postgres --namespace myapp

# Show chart default values (to understand what you can configure)
helm show values bitnami/postgresql | less
```

---

### 🎯 Beginner Project

Deploy a full application to a local Kubernetes cluster:

```bash
#!/bin/bash
# beginner-k8s-setup.sh — Deploy app + postgres to kind cluster

set -euo pipefail
log() { echo "[k8s-setup] $*"; }

# Create cluster
log "Creating kind cluster..."
kind create cluster --name dev
kubectl config use-context kind-dev

# Create namespace
kubectl create namespace myapp
kubectl config set-context --current --namespace=myapp

# Install postgres with Helm
log "Installing PostgreSQL..."
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm install postgres bitnami/postgresql \
  --namespace myapp \
  --set auth.postgresPassword=devpassword \
  --set auth.database=mydb \
  --wait                   # wait until postgres is ready before continuing

# Create app secret
kubectl create secret generic myapp-secrets \
  --from-literal=DATABASE_URL="postgres://postgres:devpassword@postgres-postgresql:5432/mydb"

# Deploy the app
kubectl apply -f - << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: myapp
spec:
  replicas: 2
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
  type: NodePort
EOF

log "Waiting for deployment..."
kubectl rollout status deployment/myapp

# Access the app
kubectl port-forward service/myapp 8080:80 &
log "App available at: http://localhost:8080"

# Simulate a rolling update
log "Updating image..."
kubectl set image deployment/myapp myapp=nginx:1.26.0
kubectl rollout status deployment/myapp

# Roll back
log "Rolling back..."
kubectl rollout undo deployment/myapp
kubectl rollout status deployment/myapp

log "Done! Use: kubectl get all -n myapp"
```

---

## 🟡 The Operator Level

---

### 1. RBAC — Access Control

RBAC (Role-Based Access Control) controls who can do what in Kubernetes. The principle: grant the minimum permissions needed, nothing more.

```yaml
# 1. ServiceAccount — an identity for pods to use
apiVersion: v1
kind: ServiceAccount
metadata:
  name: myapp-sa
  namespace: myapp

---
# 2. Role — what actions are allowed, in which namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: myapp
rules:
  # Each rule: which API group, which resources, which verbs
  - apiGroups: [""]                        # "" = core API group
    resources: ["pods", "pods/log"]        # which resources
    verbs: ["get", "list", "watch"]        # read-only actions

  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "update", "patch"]

  # Common verbs: get, list, watch, create, update, patch, delete

---
# 3. RoleBinding — bind the Role to the ServiceAccount
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: myapp-read-pods
  namespace: myapp
subjects:
  - kind: ServiceAccount
    name: myapp-sa
    namespace: myapp
  # Can also bind to users or groups:
  # - kind: User
  #   name: alice@example.com
  # - kind: Group
  #   name: devs
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io

---
# ClusterRole + ClusterRoleBinding — cluster-wide (all namespaces)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
  - apiGroups: [""]
    resources: ["nodes"]
    verbs: ["get", "list", "watch"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: monitoring-node-reader
subjects:
  - kind: ServiceAccount
    name: prometheus
    namespace: monitoring
roleRef:
  kind: ClusterRole
  name: node-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
# Use the ServiceAccount in a pod
# spec:
#   serviceAccountName: myapp-sa

# Test what a ServiceAccount can do
kubectl auth can-i get pods --as=system:serviceaccount:myapp:myapp-sa
kubectl auth can-i delete deployments --as=system:serviceaccount:myapp:myapp-sa

# List all permissions in a namespace
kubectl auth can-i --list --as=system:serviceaccount:myapp:myapp-sa -n myapp
```

---

### 2. Probes — Health Monitoring

Probes tell Kubernetes whether your container is healthy and ready to receive traffic.

```yaml
containers:
  - name: myapp
    image: myapp:1.0

    # ── Startup probe — give slow-starting apps time to initialize ──────────────
    # Kubernetes won't check liveness/readiness until this passes
    # Critical for apps that take >30s to start (JVM, Python Django, etc.)
    startupProbe:
      httpGet:
        path: /health
        port: 3000
      failureThreshold: 30      # allow 30 failures = 30 * 10s = 5 minutes to start
      periodSeconds: 10

    # ── Liveness probe — restart the container if unhealthy ────────────────────
    # "Is this container stuck/broken?"
    # If it fails: container is RESTARTED
    # Use for: detecting deadlocks, infinite loops, corrupted state
    livenessProbe:
      httpGet:
        path: /health           # your app's health endpoint
        port: 3000
        httpHeaders:
          - name: Accept
            value: application/json
      initialDelaySeconds: 10   # wait 10s after container starts before first check
      periodSeconds: 10         # check every 10 seconds
      timeoutSeconds: 5         # fail probe if no response in 5s
      failureThreshold: 3       # restart after 3 consecutive failures
      successThreshold: 1       # only need 1 success to be considered healthy

    # ── Readiness probe — stop sending traffic if not ready ────────────────────
    # "Is this container ready to serve requests?"
    # If it fails: container is REMOVED from Service endpoints (traffic stops)
    # Container is NOT restarted — just taken out of rotation
    # Use for: waiting for DB connection, cache warmup, config loading
    readinessProbe:
      httpGet:
        path: /ready            # separate endpoint from /health
        port: 3000
      initialDelaySeconds: 5
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 3
      successThreshold: 1

    # ── TCP probe (when HTTP probe is not possible) ─────────────────────────────
    # livenessProbe:
    #   tcpSocket:
    #     port: 5432
    #   periodSeconds: 10

    # ── Exec probe (run a command inside the container) ─────────────────────────
    # livenessProbe:
    #   exec:
    #     command: ["pg_isready", "-U", "postgres"]
    #   periodSeconds: 10
```

> The /health vs /ready distinction matters enormously:
> /health = "is my process alive?" (simple — just return 200)
> /ready = "am I ready to handle traffic?" (check DB connection, cache warmth, dependencies)
> During a rolling update, new pods must pass readiness before old pods are removed.
> This is what guarantees zero-downtime deployments.

---

### 3. Auto-scaling

#### Horizontal Pod Autoscaler (HPA) — scale pod count

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
  namespace: myapp
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2             # never scale below 2 (HA baseline)
  maxReplicas: 20            # never scale above 20
  metrics:
    # Scale on CPU utilization
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70    # scale up when avg CPU > 70%

    # Scale on memory utilization
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80

    # Scale on custom metric (requests per second — requires Prometheus adapter)
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "100"       # scale when avg RPS > 100 per pod

  # Control scale-down speed (prevent thrashing)
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300   # wait 5 minutes before scaling down
      policies:
        - type: Percent
          value: 50                     # scale down max 50% at a time
          periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0     # scale up immediately
      policies:
        - type: Percent
          value: 100                    # can double replicas per minute
          periodSeconds: 60
```

#### Vertical Pod Autoscaler (VPA) — right-size resource requests

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: myapp-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  updatePolicy:
    updateMode: "Off"         # "Off" = only recommend, don't change
                              # "Auto" = automatically update requests
  resourcePolicy:
    containerPolicies:
      - containerName: myapp
        minAllowed:
          cpu: "50m"
          memory: "64Mi"
        maxAllowed:
          cpu: "2"
          memory: "2Gi"
```

```bash
# Check HPA status
kubectl get hpa
# NAME         REFERENCE             TARGETS   MINPODS   MAXPODS   REPLICAS
# myapp-hpa    Deployment/myapp      45%/70%   2         20        3

# Watch HPA scaling in action
kubectl get hpa -w
```

---

### 4. Pod Disruption Budgets

A PDB ensures that during voluntary disruptions (node drains, cluster upgrades), enough pods remain available.

```yaml
# pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: myapp-pdb
  namespace: myapp
spec:
  # Option A: minimum available pods
  minAvailable: 2               # always keep at least 2 pods running

  # Option B: maximum unavailable pods
  # maxUnavailable: 1           # allow at most 1 pod to be down at a time

  # Option C: percentage
  # minAvailable: "80%"         # always keep 80% of pods running

  selector:
    matchLabels:
      app: myapp
```

> Without a PDB: a `kubectl drain node` could remove ALL pods at once — instant outage.
> With PDB minAvailable: 2: drain waits until a replacement pod is running before evicting the next pod.
> Always create a PDB for production workloads with more than 1 replica.

---

### 5. StatefulSets — For Databases

Deployments are for stateless apps. StatefulSets are for apps that need stable identity and persistent storage.

```yaml
# statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: myapp
spec:
  serviceName: postgres        # headless service name (required for StatefulSet)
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
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secrets
                  key: password
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata  # avoid volume mount issues
          volumeMounts:
            - name: pgdata
              mountPath: /var/lib/postgresql/data
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "1"
              memory: "1Gi"
          livenessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            periodSeconds: 10
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            periodSeconds: 5

  # VolumeClaimTemplates — each pod gets its own PVC automatically
  volumeClaimTemplates:
    - metadata:
        name: pgdata
      spec:
        accessModes: ["ReadWriteOnce"]    # RWO = one node at a time
        storageClassName: standard        # use cluster's default storage class
        resources:
          requests:
            storage: 10Gi

---
# Headless Service — needed by StatefulSet for pod DNS names
# postgres-0.postgres.myapp.svc.cluster.local
# postgres-1.postgres.myapp.svc.cluster.local
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: myapp
spec:
  clusterIP: None           # None = headless (no load balancing, direct pod DNS)
  selector:
    app: postgres
  ports:
    - port: 5432
```

> Why StatefulSet for databases:
> - Pods get stable names: postgres-0, postgres-1 (not random hashes)
> - postgres-0 always gets the same PVC — data is not lost on restart
> - Ordered startup/shutdown: postgres-0 starts first, shuts down last
> - Each replica gets its OWN storage (not shared)

---

### 6. Persistent Volumes

```yaml
# PersistentVolume — the actual storage (cluster admin creates this)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce             # RWO: one node at a time
    # ReadWriteMany (RWX): multiple nodes simultaneously (NFS, EFS)
    # ReadOnlyMany (ROX): multiple nodes, read-only
  persistentVolumeReclaimPolicy: Retain    # keep data after PVC deletion
  storageClassName: standard
  hostPath:
    path: /data/my-pv           # local path (dev only — use cloud storage in prod)

---
# PersistentVolumeClaim — a request for storage (your app creates this)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
  namespace: myapp
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard    # must match PV storageClassName
  resources:
    requests:
      storage: 5Gi              # request 5Gi from the 10Gi PV

---
# Use PVC in a pod
# spec:
#   volumes:
#     - name: mydata
#       persistentVolumeClaim:
#         claimName: my-pvc
#   containers:
#     - volumeMounts:
#         - name: mydata
#           mountPath: /data
```

---

### 7. Network Policies

By default, all pods can talk to all other pods. Network Policies restrict this — implement zero-trust networking.

```yaml
# networkpolicy.yaml

# Default deny all ingress traffic (start with deny-all, then add allows)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: myapp
spec:
  podSelector: {}              # matches ALL pods in namespace
  policyTypes:
    - Ingress
    - Egress

---
# Allow: app pods can receive traffic from nginx ingress only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-to-app
  namespace: myapp
spec:
  podSelector:
    matchLabels:
      app: myapp
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: ingress-nginx
      ports:
        - protocol: TCP
          port: 3000

---
# Allow: app pods can reach postgres, and nothing else (egress)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: app-egress
  namespace: myapp
spec:
  podSelector:
    matchLabels:
      app: myapp
  policyTypes:
    - Egress
  egress:
    # Allow traffic to postgres
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - protocol: TCP
          port: 5432
    # Allow DNS resolution (always needed!)
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53

---
# Allow: postgres only accepts traffic from app
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-ingress
  namespace: myapp
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: myapp
      ports:
        - protocol: TCP
          port: 5432
```

---

### 8. Resource Management

```yaml
# ResourceQuota — limit total resources per namespace
apiVersion: v1
kind: ResourceQuota
metadata:
  name: myapp-quota
  namespace: myapp
spec:
  hard:
    # Compute
    requests.cpu: "4"            # total CPU requests across all pods: 4 cores
    requests.memory: "8Gi"       # total memory requests: 8GB
    limits.cpu: "8"              # total CPU limits: 8 cores
    limits.memory: "16Gi"        # total memory limits: 16GB

    # Object counts
    pods: "50"                   # max 50 pods in this namespace
    services: "10"               # max 10 services
    persistentvolumeclaims: "10" # max 10 PVCs
    secrets: "20"                # max 20 secrets
    configmaps: "20"             # max 20 configmaps

---
# LimitRange — default and max limits per pod/container
# Prevents pods without resource limits from being created
apiVersion: v1
kind: LimitRange
metadata:
  name: myapp-limits
  namespace: myapp
spec:
  limits:
    - type: Container
      default:                   # default LIMIT (applied if not specified)
        cpu: "500m"
        memory: "256Mi"
      defaultRequest:            # default REQUEST (applied if not specified)
        cpu: "100m"
        memory: "128Mi"
      max:                       # maximum allowed limit
        cpu: "2"
        memory: "2Gi"
      min:                       # minimum allowed request
        cpu: "50m"
        memory: "64Mi"
```

---

### 🎯 Advanced Project

Production-ready Kubernetes setup with full YAML:

```yaml
# production-setup.yaml — complete production-ready manifest

# 1. Namespace with labels
apiVersion: v1
kind: Namespace
metadata:
  name: myapp
  labels:
    kubernetes.io/metadata.name: myapp
    pod-security.kubernetes.io/enforce: restricted    # Pod Security Standards

---
# 2. ServiceAccount
apiVersion: v1
kind: ServiceAccount
metadata:
  name: myapp-sa
  namespace: myapp
automountServiceAccountToken: false    # security: don't auto-mount token

---
# 3. Deployment with everything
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
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: myapp
    spec:
      serviceAccountName: myapp-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: myapp
          image: ghcr.io/org/myapp:abc1234
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          envFrom:
            - configMapRef:
                name: myapp-config
            - secretRef:
                name: myapp-secrets
          startupProbe:
            httpGet:
              path: /health
              port: 3000
            failureThreshold: 30
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            periodSeconds: 5
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}            # writable /tmp for read-only filesystem

---
# 4. HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
  namespace: myapp
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70

---
# 5. PDB
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: myapp-pdb
  namespace: myapp
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: myapp
```

---

## 🔴 The Internals Level

---

### 1. Custom Resource Definitions

CRDs extend the Kubernetes API with your own resource types. Once created, you can `kubectl get databases` just like `kubectl get pods`.

```yaml
# crd.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.mycompany.io        # plural.group
spec:
  group: mycompany.io
  scope: Namespaced                   # Namespaced or Cluster
  names:
    plural: databases
    singular: database
    kind: Database
    shortNames: ["db"]                # kubectl get db works!

  versions:
    - name: v1
      served: true
      storage: true                   # this version is stored in etcd
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: ["engine", "size"]
              properties:
                engine:
                  type: string
                  enum: ["postgres", "mysql", "redis"]
                size:
                  type: string
                  enum: ["small", "medium", "large"]
                replicas:
                  type: integer
                  minimum: 1
                  maximum: 5
                  default: 1
            status:
              type: object
              properties:
                phase:
                  type: string
                connectionString:
                  type: string
      # Printer columns — shown in kubectl get databases output
      additionalPrinterColumns:
        - name: Engine
          type: string
          jsonPath: .spec.engine
        - name: Size
          type: string
          jsonPath: .spec.size
        - name: Phase
          type: string
          jsonPath: .status.phase
        - name: Age
          type: date
          jsonPath: .metadata.creationTimestamp
```

```yaml
# Create an instance of your custom resource
apiVersion: mycompany.io/v1
kind: Database
metadata:
  name: my-postgres
  namespace: myapp
spec:
  engine: postgres
  size: medium
  replicas: 1
```

```bash
kubectl get databases
kubectl describe database my-postgres
kubectl delete database my-postgres
```

---

### 2. Operators — Automate Everything

An Operator is a controller that watches your CRD and takes actions to reconcile desired vs actual state. It encodes human operational knowledge into code.

```bash
# Bootstrap an operator with operator-sdk
operator-sdk init \
  --domain mycompany.io \
  --repo github.com/myorg/db-operator

operator-sdk create api \
  --group mycompany \
  --version v1 \
  --kind Database \
  --resource \
  --controller
```

```go
// controllers/database_controller.go — the reconcile loop

func (r *DatabaseReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    log := log.FromContext(ctx)

    // 1. Fetch the Database resource that triggered this reconcile
    db := &mycompanyv1.Database{}
    if err := r.Get(ctx, req.NamespacedName, db); err != nil {
        if errors.IsNotFound(err) {
            return ctrl.Result{}, nil    // deleted — nothing to do
        }
        return ctrl.Result{}, err
    }

    // 2. Create or update the StatefulSet
    sts := r.buildStatefulSet(db)
    existingSts := &appsv1.StatefulSet{}
    err := r.Get(ctx, types.NamespacedName{Name: sts.Name, Namespace: sts.Namespace}, existingSts)
    if errors.IsNotFound(err) {
        log.Info("Creating StatefulSet", "name", sts.Name)
        if err := r.Create(ctx, sts); err != nil {
            return ctrl.Result{}, err
        }
    } else if err == nil {
        log.Info("Updating StatefulSet", "name", sts.Name)
        existingSts.Spec = sts.Spec
        if err := r.Update(ctx, existingSts); err != nil {
            return ctrl.Result{}, err
        }
    }

    // 3. Create or update the Service
    svc := r.buildService(db)
    // ... same pattern

    // 4. Update the status
    db.Status.Phase = "Running"
    db.Status.ConnectionString = fmt.Sprintf("postgres://...@%s:5432/%s", svc.Name, db.Spec.DatabaseName)
    if err := r.Status().Update(ctx, db); err != nil {
        return ctrl.Result{}, err
    }

    // 5. Requeue after 30 seconds for drift detection
    return ctrl.Result{RequeueAfter: 30 * time.Second}, nil
}
```

---

### 3. Admission Webhooks and Kyverno

Admission webhooks intercept API requests before they are stored in etcd. Use them to validate or mutate resources.

```bash
# Install Kyverno — policy as code without writing Go
kubectl apply -f https://github.com/kyverno/kyverno/releases/latest/download/install.yaml

# Wait for Kyverno to be ready
kubectl rollout status deployment kyverno -n kyverno
```

```yaml
# kyverno-policies.yaml

# Policy 1: Require images from approved registry only
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-approved-registry
spec:
  validationFailureAction: Enforce   # Enforce = reject, Audit = log only
  rules:
    - name: check-registry
      match:
        any:
          - resources:
              kinds: [Pod]
      validate:
        message: "Images must come from ghcr.io/myorg or docker.io/library"
        pattern:
          spec:
            containers:
              - image: "ghcr.io/myorg/* | docker.io/library/*"

---
# Policy 2: Require resource limits on all containers
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-resource-limits
spec:
  validationFailureAction: Enforce
  rules:
    - name: check-limits
      match:
        any:
          - resources:
              kinds: [Pod]
      validate:
        message: "CPU and memory limits are required"
        pattern:
          spec:
            containers:
              - resources:
                  limits:
                    cpu: "?*"
                    memory: "?*"

---
# Policy 3: Mutate — automatically add labels to all pods
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-labels
spec:
  rules:
    - name: add-team-label
      match:
        any:
          - resources:
              kinds: [Pod]
      mutate:
        patchStrategicMerge:
          metadata:
            labels:
              managed-by: kyverno
              environment: "{{request.namespace}}"

---
# Policy 4: Generate — auto-create NetworkPolicy for every new namespace
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: generate-default-networkpolicy
spec:
  rules:
    - name: default-deny
      match:
        any:
          - resources:
              kinds: [Namespace]
      generate:
        apiVersion: networking.k8s.io/v1
        kind: NetworkPolicy
        name: default-deny-all
        namespace: "{{request.object.metadata.name}}"
        data:
          spec:
            podSelector: {}
            policyTypes:
              - Ingress
              - Egress
```

```bash
# Check policy reports
kubectl get policyreport -A
kubectl get clusterpolicyreport

# Test a policy without applying
kyverno apply kyverno-policies.yaml --resource pod.yaml
```

---

### 4. GitOps with ArgoCD

GitOps means your Git repo is the single source of truth for cluster state. ArgoCD watches your repo and syncs the cluster to match.

```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for ArgoCD to start
kubectl rollout status deployment argocd-server -n argocd

# Get initial admin password
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath='{.data.password}' | base64 --decode

# Access ArgoCD UI
kubectl port-forward service/argocd-server -n argocd 8080:443
# Open: https://localhost:8080

# Install ArgoCD CLI
brew install argocd
argocd login localhost:8080 --username admin --password <password> --insecure
```

```yaml
# Create an ArgoCD Application (deploy from Git)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default

  # Where to pull the manifests from
  source:
    repoURL: https://github.com/myorg/gitops-repo
    targetRevision: HEAD               # track the HEAD of main branch
    path: apps/myapp                   # subdirectory in the repo

    # If using Helm:
    # helm:
    #   valueFiles:
    #     - values-production.yaml

  # Where to deploy
  destination:
    server: https://kubernetes.default.svc   # in-cluster
    namespace: myapp

  # Sync policy
  syncPolicy:
    automated:
      prune: true                      # delete resources removed from Git
      selfHeal: true                   # revert manual changes to match Git
    syncOptions:
      - CreateNamespace=true           # create namespace if it doesn't exist
      - PrunePropagationPolicy=foreground
```

```bash
# Check app status
argocd app list
argocd app get myapp
argocd app sync myapp                  # manual sync

# Trigger from CI/CD (update image tag in Git, ArgoCD picks it up)
# The GitOps workflow:
# 1. CI builds new image: myapp:abc1234
# 2. CI updates apps/myapp/deployment.yaml to use myapp:abc1234
# 3. CI commits and pushes to gitops-repo
# 4. ArgoCD detects change, syncs cluster automatically
# 5. New pods roll out — zero downtime
```

---

### 5. Multi-Cluster with ApplicationSets

```yaml
# ApplicationSet — deploy the same app to multiple clusters automatically
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: myapp-all-clusters
  namespace: argocd
spec:
  generators:
    # Generator 1: target all registered clusters
    - clusters: {}

    # Generator 2: matrix — combine cluster list with environment list
    # - matrix:
    #     generators:
    #       - clusters: {}
    #       - list:
    #           elements:
    #             - env: staging
    #             - env: production

  template:
    metadata:
      name: "{{name}}-myapp"          # {{name}} = cluster name
    spec:
      project: default
      source:
        repoURL: https://github.com/myorg/gitops-repo
        targetRevision: HEAD
        path: apps/myapp
        helm:
          valueFiles:
            - "values-{{metadata.labels.env}}.yaml"   # per-cluster values
      destination:
        server: "{{server}}"           # {{server}} = cluster API endpoint
        namespace: myapp
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

---

### 6. etcd — The Brain of Kubernetes

etcd is the distributed key-value store that holds all cluster state. Understanding it helps you recover from disasters.

```bash
# etcd stores everything about your cluster
# Namespaces, deployments, pods, secrets, configmaps — all in etcd

# Backup etcd (CRITICAL — do this regularly in production!)
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-$(date +%Y%m%d-%H%M%S).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify backup integrity
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-backup.db --write-out=table

# Restore from backup
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-backup.db \
  --data-dir=/var/lib/etcd-restored

# Inspect etcd data directly (careful — understanding only, never modify directly!)
ETCDCTL_API=3 etcdctl get / --prefix --keys-only | head -30
ETCDCTL_API=3 etcdctl get /registry/deployments/myapp/myapp

# On managed clusters (EKS, GKE, AKS) — etcd is managed for you
# Take snapshots via Velero instead:
velero backup create my-backup --include-namespaces myapp
velero restore create --from-backup my-backup
```

---

### 🎯 Professional Project

Build a Kubernetes Operator for a WebApp CRD:

```yaml
# webapp-crd.yaml — the custom resource definition

apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: webapps.mycompany.io
spec:
  group: mycompany.io
  scope: Namespaced
  names:
    plural: webapps
    singular: webapp
    kind: WebApp
    shortNames: ["wa"]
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
              required: ["image", "replicas", "domain"]
              properties:
                image:
                  type: string
                replicas:
                  type: integer
                  minimum: 1
                domain:
                  type: string
                tls:
                  type: boolean
                  default: true
            status:
              type: object
              properties:
                phase:
                  type: string
                url:
                  type: string
                availableReplicas:
                  type: integer
      additionalPrinterColumns:
        - name: Image
          type: string
          jsonPath: .spec.image
        - name: Replicas
          type: integer
          jsonPath: .spec.replicas
        - name: Domain
          type: string
          jsonPath: .spec.domain
        - name: Phase
          type: string
          jsonPath: .status.phase
        - name: URL
          type: string
          jsonPath: .status.url
```

```yaml
# Example: create a webapp with one line
apiVersion: mycompany.io/v1
kind: WebApp
metadata:
  name: my-store
  namespace: production
spec:
  image: ghcr.io/myorg/my-store:v2.1.0
  replicas: 3
  domain: store.example.com
  tls: true

# The operator creates automatically:
# - Deployment (3 replicas, probes, resource limits, security context)
# - Service (ClusterIP)
# - Ingress (with TLS annotation for cert-manager)
# - CertManager Certificate (Let's Encrypt)
# - HPA (scale 3-20 on CPU 70%)
# - PDB (minAvailable: 2)
# - NetworkPolicy (only accept ingress traffic)
```

---

## 🔥 Debugging Playbook

### Pod is stuck in Pending

```bash
kubectl describe pod <name> -n myapp
# Look at Events section:

# "Insufficient cpu" or "Insufficient memory"
# -> Node doesn't have enough resources
kubectl top nodes                          # check node usage
kubectl describe node <node-name>         # check allocatable vs requested

# "0/3 nodes are available: 3 node(s) had untolerated taint"
# -> Pod needs to tolerate a node taint
kubectl get nodes -o json | jq '.items[].spec.taints'

# "no persistent volumes available for this claim"
# -> No PV matches the PVC request
kubectl get pv                             # list available PVs
kubectl get pvc -n myapp                  # list PVCs and their status
```

### Pod is CrashLoopBackOff

```bash
# See what the container printed before crashing
kubectl logs <pod-name> -n myapp --previous

# Get more details
kubectl describe pod <pod-name> -n myapp
# Look for: Exit Code, Last State, Reason

# Common exit codes:
# Exit Code 1   = application error (check logs)
# Exit Code 137 = OOMKilled (container exceeded memory limit) OR SIGKILL
# Exit Code 143 = SIGTERM (graceful shutdown — was it terminated intentionally?)

# Check if OOMKilled
kubectl get pod <pod-name> -n myapp -o json | jq '.status.containerStatuses[].lastState'
```

### Service not routing traffic

```bash
# Step 1: Does the service exist?
kubectl get service myapp -n myapp

# Step 2: Do the labels match?
kubectl get pods -n myapp --show-labels
kubectl get service myapp -n myapp -o yaml | grep selector
# selector labels must match pod labels exactly

# Step 3: Are there endpoints?
kubectl get endpoints myapp -n myapp
# Empty endpoints = no pods match the selector
# NAME    ENDPOINTS   AGE
# myapp   <none>      5m   <- problem! no pods selected

# Step 4: Can a pod reach the service?
kubectl run debug --image=busybox -it --rm -- wget -qO- http://myapp:80
```

### Deployment rollout stuck

```bash
kubectl rollout status deployment/myapp -n myapp
# "Waiting for deployment to finish: 1 out of 3 new replicas have been updated"

# Check why new pods are not ready
kubectl get pods -n myapp
kubectl describe pod <new-pod-name> -n myapp   # look for readiness probe failures

# Check if readiness probe is failing
kubectl logs <new-pod-name> -n myapp

# Rollback immediately
kubectl rollout undo deployment/myapp -n myapp
```

---

## ❌ Common Mistakes and How to Avoid Them

| Mistake | What goes wrong | Fix |
|---------|----------------|-----|
| No resource requests/limits | Pod can use all node resources — starves other pods | Always set both requests AND limits |
| No readiness probe | Traffic sent to pods before app is ready — errors during deploy | Add readinessProbe to every container |
| No PDB | Node drain kills all pods simultaneously | Add PodDisruptionBudget for all production Deployments |
| Using `latest` image tag | No rollback possible — unknown what is actually running | Always use specific image tags (commit SHA or version) |
| Secrets in ConfigMaps or env in plaintext | Secrets visible to anyone with kubectl access | Use Secrets (not ConfigMaps) for sensitive data. Use Sealed Secrets or External Secrets in production. |
| No resource quotas on namespaces | One bad deployment consumes entire cluster | Add ResourceQuota to every namespace |
| Connecting directly to pod IPs | Pod IP changes on restart — connection breaks | Always use Service DNS names |
| StatefulSet with Deployment | Database pods can run multiple replicas with shared storage — data corruption | Use StatefulSet for databases, Deployment for stateless apps |
| kubectl edit in production | Manual change not tracked in Git — next GitOps sync overwrites it | Use GitOps: all changes via Git, never direct kubectl edit in prod |
| Not backing up etcd | Cluster disaster = total data loss | Set up regular etcd backups (or use Velero on managed clusters) |
| Running pods as root | Container escape gives attacker root on the node | Set securityContext.runAsNonRoot: true |

---

## ⚡ Quick Reference Cheatsheet

```bash
### CONTEXT
kubectl config get-contexts              # list clusters
kubectl config use-context kind-dev      # switch cluster
kubectl config set-context --current --namespace=myapp  # set default namespace

### GET
kubectl get pods -A                      # all pods, all namespaces
kubectl get all -n myapp                 # everything in namespace
kubectl get pods -l app=myapp            # filter by label
kubectl get pods -o wide                 # with node and IP
kubectl get pods -w                      # watch live

### DESCRIBE AND DEBUG
kubectl describe pod <name>              # full details + events
kubectl logs <name> -f                   # follow logs
kubectl logs <name> --previous           # logs from crashed container
kubectl exec -it <name> -- sh            # shell into pod
kubectl port-forward service/<svc> 8080:80  # local access

### APPLY AND DELETE
kubectl apply -f file.yaml               # create or update
kubectl apply -f ./k8s/                  # apply directory
kubectl delete -f file.yaml              # delete
kubectl delete pod <name> --force        # force delete stuck pod

### DEPLOYMENTS
kubectl rollout status deployment/<name> # check rollout
kubectl rollout history deployment/<name># see history
kubectl rollout undo deployment/<name>   # roll back
kubectl set image deployment/<d> <c>=<image>:<tag>  # update image
kubectl scale deployment/<name> --replicas=5  # scale

### NODES
kubectl get nodes                        # list nodes
kubectl describe node <name>             # node details
kubectl top nodes                        # CPU/memory usage
kubectl drain <name> --ignore-daemonsets # drain node (maintenance)
kubectl cordon <name>                    # stop scheduling on node
kubectl uncordon <name>                  # re-enable scheduling

### TROUBLESHOOT
kubectl top pods -n myapp                # CPU/memory per pod
kubectl get events -n myapp --sort-by='.lastTimestamp'   # recent events
kubectl auth can-i create pods           # check your permissions
kubectl api-resources                    # list all resource types

### HELM
helm install <release> <chart> --namespace <ns>
helm upgrade <release> <chart> -f values.yaml
helm rollback <release> <revision>
helm uninstall <release>
helm list -A
```

---

## 📚 Resources and Certifications

| Resource | Type | Level |
|----------|------|-------|
| [Kubernetes Docs](https://kubernetes.io/docs) | Official reference | All |
| [KillerCoda](https://killercoda.com/kubernetes) | Free browser labs | Beginner |
| [KodeKloud](https://kodekloud.com) | Video course + labs | Beginner–Advanced |
| [Kubernetes the Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) | Build k8s from scratch | Advanced |
| [Kyverno Docs](https://kyverno.io/docs/) | Policy engine | Advanced |
| [ArgoCD Docs](https://argo-cd.readthedocs.io) | GitOps | Advanced |
| [Operator SDK](https://sdk.operatorframework.io) | Build operators | Professional |
| [killer.sh](https://killer.sh) | CKA/CKAD/CKS simulator | Exam prep |

### Certifications — in recommended order

**CKAD — Certified Kubernetes Application Developer**
- Focus: deploying and managing apps on Kubernetes
- Exam: 2 hours, hands-on terminal tasks
- Target: after completing Beginner + Advanced sections
- Prep: KodeKloud CKAD course + killer.sh practice exam

**CKA — Certified Kubernetes Administrator**
- Focus: cluster administration, networking, storage, troubleshooting
- Exam: 2 hours, harder than CKAD
- Target: after CKAD + real cluster experience
- Prep: Kubernetes the Hard Way + killer.sh

**CKS — Certified Kubernetes Security Specialist**
- Focus: supply chain, cluster hardening, runtime security
- Prerequisite: CKA required
- Target: after CKA + security experience
- Prep: requires deep understanding of Falco, Trivy, Kyverno, OPA

---

**Built for DevOps engineers**

*Kubernetes is not a technology you learn in a week. It is a platform you understand more deeply every month you operate it. Start with Deployments and Services. Everything else builds from there.*