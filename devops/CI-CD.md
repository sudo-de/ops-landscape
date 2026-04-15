# CI/CD

> Continuous Integration, Continuous Delivery. Automate the path from code to production. Every commit tested. Every deployment repeatable. No more "it works on my machine."

---

## Why CI/CD

- Catch bugs in minutes, not in prod
- Deploy 10x a day instead of once a quarter
- Remove the fear from shipping
- The only sustainable way to run software at scale

---

## Beginner

### Core concepts

```
CI — Continuous Integration
     Every push triggers automated build + test
     Goal: know within minutes if your change broke something

CD — Continuous Delivery
     Every passing build is ready to deploy
     Deployment to prod is a button or automatic

Pipeline — a series of stages (build → test → scan → deploy)
Runner   — the machine that executes your pipeline
Artifact — the output of a build (Docker image, binary, package)
Stage    — a logical group of steps in a pipeline
```

### GitHub Actions — your first pipeline

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
```

### Build and push Docker image

```yaml
  build:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:latest
            ghcr.io/${{ github.repository }}:${{ github.sha }}
```

### Secrets

```bash
# Add secrets in GitHub → Settings → Secrets and variables → Actions
# Reference in workflow:
${{ secrets.DATABASE_URL }}
${{ secrets.API_KEY }}

# Environment-specific secrets
${{ secrets.prod.DATABASE_URL }}
```

### Project — beginner

Build a CI pipeline that on every push to `main`:
1. Installs dependencies
2. Runs linter
3. Runs unit tests
4. Builds Docker image
5. Pushes to GHCR
6. Posts a Slack notification on failure

---

## Advanced

### Full CI/CD pipeline with deployment

```yaml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:

env:
  IMAGE: ghcr.io/${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage
      - uses: codecov/codecov-action@v4

  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'

  build:
    needs: [test, security]
    runs-on: ubuntu-latest
    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.IMAGE }}
          tags: |
            type=sha,prefix=
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - uses: azure/k8s-set-context@v3
        with:
          kubeconfig: ${{ secrets.KUBE_CONFIG_STAGING }}
      - run: |
          kubectl set image deployment/myapp \
            myapp=${{ env.IMAGE }}:${{ github.sha }} \
            -n myapp
          kubectl rollout status deployment/myapp -n myapp

  deploy-prod:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production      # requires manual approval
    steps:
      - uses: actions/checkout@v4
      - uses: azure/k8s-set-context@v3
        with:
          kubeconfig: ${{ secrets.KUBE_CONFIG_PROD }}
      - run: |
          kubectl set image deployment/myapp \
            myapp=${{ env.IMAGE }}:${{ github.sha }} \
            -n myapp
          kubectl rollout status deployment/myapp -n myapp
```

### DORA metrics

Track these four metrics — they define elite DevOps performance:

```
Deployment Frequency    — how often you deploy to prod
                          Elite: multiple times per day

Lead Time for Changes   — time from commit to prod
                          Elite: less than 1 hour

Change Failure Rate     — % of deployments causing incidents
                          Elite: 0–15%

Time to Restore         — time to recover from a failure
                          Elite: less than 1 hour
```

### Branch strategy — trunk-based development

```
main ─────────────────────────────────────────► prod
         │          │           │
      feat/a      feat/b      feat/c
     (short-lived, merged in < 1 day)

Rules:
- No long-lived feature branches
- Feature flags for incomplete features
- Every merge to main triggers CI/CD
- Hotfixes go directly to main
```

### Canary deployments

```yaml
# Argo Rollouts — canary with traffic splitting
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: myapp
spec:
  replicas: 10
  strategy:
    canary:
      steps:
        - setWeight: 10         # send 10% of traffic to new version
        - pause: {duration: 5m} # wait and observe
        - setWeight: 50
        - pause: {duration: 5m}
        - setWeight: 100         # full rollout
      analysis:
        templates:
          - templateName: success-rate
        args:
          - name: service-name
            value: myapp
```

### Reusable workflows

```yaml
# .github/workflows/deploy.yml — reusable
on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      image-tag:
        required: true
        type: string
    secrets:
      KUBE_CONFIG:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - run: |
          kubectl set image deployment/myapp \
            myapp=ghcr.io/org/myapp:${{ inputs.image-tag }}
```

### Project — advanced

Full pipeline with promotion flow:
1. PR → lint + test + security scan
2. Merge to `main` → build image tagged with SHA
3. Auto-deploy to `staging` → run smoke tests
4. Manual approval gate → deploy to `prod`
5. Canary rollout in prod (10% → 50% → 100%)
6. Auto-rollback if error rate exceeds 5%
7. Post DORA metrics to Datadog

---

## Pro

### Self-hosted runners

```yaml
# Run your pipeline on your own infrastructure
runs-on: self-hosted

# Runner in Kubernetes (Actions Runner Controller)
apiVersion: actions.summerwind.dev/v1alpha1
kind: RunnerDeployment
metadata:
  name: github-runner
spec:
  replicas: 5
  template:
    spec:
      repository: org/repo
      image: summerwind/actions-runner:latest
```

### Pipeline-as-code — reusable across repos

```yaml
# Central pipeline library repo: org/pipelines
# Call from any repo:

jobs:
  build:
    uses: org/pipelines/.github/workflows/docker-build.yml@main
    with:
      image-name: myapp
    secrets: inherit
```

### Progressive delivery with feature flags

```javascript
// LaunchDarkly / Flagsmith / Unleash
const client = LaunchDarkly.init(SDK_KEY);

const showNewCheckout = await client.variation(
  'new-checkout-flow',
  { key: userId },
  false              // default value
);

if (showNewCheckout) {
  // new experience
} else {
  // old experience
}
```

```bash
# Ship code to 100% of users, enable feature for 1% → 10% → 100%
# Roll back a feature without a deployment — just toggle the flag
```

### Supply chain security in CI

```yaml
- name: Generate SBOM
  uses: anchore/sbom-action@v0
  with:
    image: ghcr.io/org/myapp:${{ github.sha }}

- name: Sign image with Cosign
  uses: sigstore/cosign-installer@v3
- run: |
    cosign sign \
      --yes \
      ghcr.io/org/myapp:${{ github.sha }}

- name: Attest SBOM
  run: |
    cosign attest \
      --yes \
      --predicate sbom.json \
      ghcr.io/org/myapp:${{ github.sha }}
```

### Project — pro

Build a platform-level CI/CD system:
1. Central reusable workflow library used by 10+ repos
2. Self-hosted runners on Kubernetes with autoscaling
3. Build cache shared across all pipelines (reduce build time by 60%+)
4. Every image signed, SBOM generated and attested
5. Admission webhook in k8s rejects unsigned images
6. DORA metrics dashboard in Grafana
7. Pipeline duration SLO — alert if build takes over 10 minutes

---

## Cheat sheet

```bash
# GitHub Actions
gh workflow list                           # list workflows
gh workflow run ci.yml                     # trigger manually
gh run list --workflow=ci.yml              # list runs
gh run view <run-id>                       # view run details
gh run watch                               # watch current run

# Useful patterns
actions/cache          — cache node_modules, pip, maven between runs
actions/artifact       — upload/download files between jobs
actions/github-script  — run JS against GitHub API in pipeline
concurrency:           — cancel in-progress runs on new push
timeout-minutes: 10    — fail job if it runs too long
```

---

## Resources

| Resource | Type | Level |
|---|---|---|
| [GitHub Actions docs](https://docs.github.com/en/actions) | Official | All |
| [Awesome GitHub Actions](https://github.com/sdras/awesome-actions) | Curated list | All |
| [DORA metrics](https://dora.dev) | Research | Advanced |
| [Argo Rollouts](https://argoproj.github.io/rollouts/) | Tool | Advanced |
| [Actions Runner Controller](https://github.com/actions/actions-runner-controller) | Tool | Pro |
| [Sigstore/Cosign](https://sigstore.dev) | Tool | Pro |
| [Accelerate book](https://itrevolution.com/product/accelerate/) | Book | Advanced |
