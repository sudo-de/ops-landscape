# Zero to hero — ops learning roadmap

> From "what is a terminal" to designing platforms that thousands of engineers build on.  
> This is a self-paced, project-driven path. No degree required. No bootcamp required. Just you, a terminal, and time.

---

## How to use this

- **Do the projects.** Reading without doing teaches you nothing. Every phase has hands-on work.
- **Go slow at the foundation.** Phase 1 is the most important. Rushing it means rebuilding it later.
- **Don't skip phases.** Each one assumes the previous. Kubernetes without Linux is guesswork.
- **Freedom** = when you can design systems other engineers depend on. That's the destination.

---

## Phase 0 — Mindset & setup (week 1)

Before writing a single command, set up your environment and learn how to learn.

### Tools to install
- A Linux machine — use WSL2 on Windows, or spin up a free Ubuntu VM on Oracle Cloud (always-free tier)
- `git` — version control everything from day one
- A terminal you love — `wezterm`, `ghostty`, or just the default
- A text editor — VSCode or Neovim
- A notes system — Obsidian, Notion, or plain markdown files

### Mindset
- You will be confused constantly. That is the job.
- "I don't know yet" is fine. "I'll never know" is not.
- Google, docs, and man pages are your primary tools. AI is your rubber duck.
- Build something. Break it. Fix it. That loop is the curriculum.

---

## Phase 1 — Linux & networking foundation (weeks 2–6)

> This is the ground floor. Everything else is built on top of it.

### Week 2–3: Linux fundamentals

**Learn**
- Filesystem hierarchy — what lives in `/etc`, `/var`, `/usr`, `/proc`
- Users, groups, permissions — `chmod`, `chown`, `sudo`
- Processes — `ps`, `top`, `htop`, `kill`, `nice`
- File manipulation — `grep`, `awk`, `sed`, `find`, `xargs`
- Shell scripting — `bash`, variables, loops, conditionals, functions
- Package management — `apt`, `dnf`, `snap`
- `systemd` — managing services, `journalctl` logs

**Project:** Write a bash script that monitors disk usage and sends an alert (echo to a log file) when any partition exceeds 80%.

**Resources**
- [The Linux Command Line](https://linuxcommand.org/tlcl.php) — free book, read chapters 1–10
- `man` pages — run `man grep`, `man awk`, read them
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) — gamified Linux CLI practice

---

### Week 4–5: Networking

**Learn**
- TCP/IP model — IP, TCP, UDP, ICMP
- DNS — how resolution works, `dig`, `nslookup`
- HTTP/HTTPS — request/response cycle, status codes, headers
- Tools — `curl`, `ping`, `traceroute`, `netstat`, `ss`, `tcpdump`
- Firewalls — `ufw`, `iptables` basics
- SSH — key pairs, `~/.ssh/config`, tunnelling

**Project:** Set up a Linux VM, install nginx, serve a static HTML page, configure a firewall to only allow ports 22 and 80, and SSH tunnel into it from your machine.

**Resources**
- [Computer Networking: A Top-Down Approach](https://gaia.cs.umass.edu/kurose_ross/online_lectures.htm) — first 3 chapters
- [Julia Evans' networking zines](https://wizardzines.com) — DNS, HTTP, TCP all covered

---

### Week 6: Git & version control

**Learn**
- `git init`, `clone`, `add`, `commit`, `push`, `pull`
- Branching — `branch`, `checkout`, `merge`, `rebase`
- Pull requests and code review flow
- `.gitignore`, `git stash`, `git log --oneline`
- Conflict resolution

**Project:** Create a GitHub repo, add your bash scripts from week 2–3, practice branching, open a PR, merge it.

**Checkpoint:** You can navigate a Linux system, write bash scripts, understand how data moves over a network, and version-control your work.

---

## Phase 2 — Containers & infrastructure (weeks 7–12)

> Learn to package software and manage infrastructure as code.

### Week 7–8: Docker

**Learn**
- What containers are and why they exist (vs VMs)
- `Dockerfile` — `FROM`, `RUN`, `COPY`, `CMD`, `ENTRYPOINT`
- `docker build`, `docker run`, `docker ps`, `docker exec`
- Volumes and bind mounts
- `docker-compose` — multi-container apps
- Docker networking — bridge, host, overlay
- Image layers and caching
- Pushing to Docker Hub / GitHub Container Registry

**Project:** Containerise a simple Node.js or Python web app. Add a Postgres container. Wire them together with `docker-compose`. Make it start with a single `docker compose up`.

**Resources**
- [Docker docs — Get started](https://docs.docker.com/get-started/)
- [Play with Docker](https://labs.play-with-docker.com/) — free browser-based Docker playground

---

### Week 9–10: Kubernetes

**Learn**
- Why Kubernetes exists — what it solves that Docker alone doesn't
- Core objects — Pod, Deployment, Service, ConfigMap, Secret, Namespace
- `kubectl` — `get`, `describe`, `apply`, `logs`, `exec`, `port-forward`
- YAML manifests — writing and applying them
- Services — ClusterIP, NodePort, LoadBalancer
- Helm — installing charts, `values.yaml`, templating basics
- Rolling updates and rollbacks

**Project:** Deploy your containerised app from week 7–8 to a local Kubernetes cluster (use `kind` or `minikube`). Expose it via a Service. Roll out an update without downtime. Roll it back.

**Resources**
- [Kubernetes docs](https://kubernetes.io/docs/home/) — concepts section
- [KillerCoda](https://killercoda.com) — interactive k8s scenarios, free
- [CKA certification](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/) — target this at advanced level

---

### Week 11–12: Infrastructure as code

**Learn**
- Terraform — HCL syntax, `init`, `plan`, `apply`, `destroy`
- Resources, variables, outputs, modules
- Remote state — S3 + DynamoDB for locking
- Providers — AWS, GCP, or Azure (pick one)
- Ansible basics — playbooks, inventory, roles

**Project:** Use Terraform to provision a VPC, a VM, and a security group on your chosen cloud provider. Install nginx on the VM using an Ansible playbook triggered from Terraform's `local-exec`.

**Resources**
- [Terraform docs](https://developer.hashicorp.com/terraform/docs)
- [Ansible docs](https://docs.ansible.com)
- [A Cloud Guru](https://acloudguru.com) or [freeCodeCamp Terraform course](https://www.youtube.com/watch?v=SLB_c_ayRMo) on YouTube

**Checkpoint:** You can containerise any app, deploy it to Kubernetes, and provision cloud infrastructure with code.

---

## Phase 3 — DevOps & CI/CD (weeks 13–18)

> Automate everything. Ship code safely and repeatedly.

### Week 13–14: CI/CD pipelines

**Learn**
- What CI/CD is and why it matters
- GitHub Actions — workflows, jobs, steps, triggers, secrets
- Build → Test → Lint → Docker build → Push → Deploy pipeline
- Environment promotion — dev → staging → prod
- Branch strategies — trunk-based development vs GitFlow

**Project:** Build a full CI/CD pipeline for your app: on push to `main`, run tests, build a Docker image, push to a registry, and deploy to your Kubernetes cluster using `kubectl apply`.

**Resources**
- [GitHub Actions docs](https://docs.github.com/en/actions)
- [DevOps with GitHub Actions](https://www.youtube.com/watch?v=R8_veQiYBjI) — freeCodeCamp

---

### Week 15–16: Observability

**Learn**
- The three pillars — logs, metrics, traces
- Prometheus — scraping, PromQL, alerting rules
- Grafana — dashboards, alert routing
- Loki — log aggregation
- OpenTelemetry — instrumentation basics
- SLIs, SLOs, error budgets — what they mean and how to define them

**Project:** Deploy the Prometheus + Grafana stack to your Kubernetes cluster. Instrument your app to expose a `/metrics` endpoint. Build a dashboard. Set an SLO (e.g. 99.9% of requests under 200ms). Create an alert that fires when it's breached.

**Resources**
- [Prometheus docs](https://prometheus.io/docs/introduction/overview/)
- [Grafana docs](https://grafana.com/docs/)
- [Google SRE book](https://sre.google/sre-book/table-of-contents/) — free online, chapters on SLOs

---

### Week 17–18: GitOps

**Learn**
- GitOps principles — Git as the source of truth
- ArgoCD — installation, app syncing, UI, CLI
- Application sets and app-of-apps pattern
- Flux — alternative to ArgoCD, image automation
- Rollback via Git revert

**Project:** Replace your `kubectl apply` CI step with ArgoCD. Any merge to `main` triggers a sync. Practice rolling back by reverting a commit and watching ArgoCD reconcile.

**Checkpoint:** You have a fully automated pipeline: code push → tests → build → deploy → monitor. You can see what's happening in production at any time.

---

## Phase 4 — Security (weeks 19–23)

> Build security in. Don't bolt it on.

### Week 19–20: DevSecOps

**Learn**
- Secrets management — never commit secrets; use Vault or cloud secret managers
- SAST — static analysis in CI (CodeQL, Semgrep)
- SCA — dependency scanning (Snyk, Dependabot, Trivy)
- Container scanning — `trivy image`
- IaC scanning — Checkov, tfsec
- SBOM — software bill of materials

**Project:** Add to your CI pipeline: secrets scanning (TruffleHog), dependency scanning (Trivy), and IaC scanning (Checkov). Make the pipeline fail on critical vulnerabilities.

---

### Week 21–22: Runtime security & SecOps

**Learn**
- RBAC in Kubernetes — roles, role bindings, service accounts
- Network policies — restricting pod-to-pod traffic
- Pod security standards — restricted, baseline
- Falco — runtime threat detection
- Basic SIEM concepts — log aggregation, alert rules
- Incident response basics — runbooks, post-mortems

**Project:** Lock down your Kubernetes cluster: apply network policies, set pod security standards, install Falco, and write a runbook for a simulated incident (e.g. unexpected container with shell access).

---

### Week 23: Zero-trust & supply chain

**Learn**
- Zero-trust principles — never trust, always verify
- mTLS with service mesh (Linkerd or Istio basics)
- Sigstore — signing container images
- SLSA framework — supply chain levels
- Compliance as code — OPA, Kyverno policies

**Checkpoint:** Your system has security gates at every stage — code, build, deploy, and runtime.

---

## Phase 5 — AI & data track (weeks 24–30)

> The fastest-growing Ops frontier. Choose DataOps, MLOps, or LLMOps based on your direction.

### Week 24–25: DataOps

**Learn**
- SQL — intermediate to advanced (window functions, CTEs, indexes)
- dbt — models, tests, documentation, lineage
- Airflow — DAGs, operators, sensors, XComs
- Data quality — Great Expectations
- Data contracts and schema versioning
- Observability for data — Monte Carlo, re_data

**Project:** Build a dbt + Airflow pipeline: ingest raw CSV data, transform it with dbt models, test data quality with Great Expectations, and schedule it in Airflow.

---

### Week 26–27: MLOps

**Learn**
- ML lifecycle — data → train → evaluate → serve → monitor
- MLflow — experiment tracking, model registry
- Feature stores — Feast basics
- Model serving — BentoML, Seldon, or Triton
- Drift detection — Evidently AI
- A/B testing models in production

**Project:** Train a simple sklearn model, track experiments in MLflow, register the best model, serve it as an API, and add drift detection that alerts when input data distribution shifts.

---

### Week 28–30: LLMOps

**Learn**
- LLM API usage — OpenAI / Anthropic API, rate limits, token budgets
- Prompt engineering and versioning
- RAG — chunking, embeddings, vector DBs (Chroma, Pinecone, Weaviate)
- Evals — LangSmith, RAGAS, custom eval harnesses
- Fine-tuning workflow basics
- Guardrails — hallucination detection, PII filtering
- LLM gateway — routing, caching, cost tracking

**Project:** Build a RAG-based Q&A app over a document corpus. Version your prompts in Git. Add an eval suite that runs in CI. Track token costs per query. Add a guardrail that blocks responses containing PII.

**Checkpoint:** You can operate AI/data systems in production — not just experiment locally.

---

## Phase 6 — Platform & pro level (weeks 31–40)

> Stop using platforms. Start building them.

### Internal developer platform

**Learn**
- Platform engineering principles — cognitive load, golden paths, self-service
- Backstage — software catalog, TechDocs, scaffolder templates
- Platform-as-product thinking — treat devs as customers
- Developer experience metrics — DORA metrics, SPACE framework

**Project:** Set up a Backstage instance. Register your services in the catalog. Create a scaffolder template that generates a new service repo with CI/CD pre-wired.

---

### Advanced Kubernetes

**Learn**
- Custom Resource Definitions (CRDs)
- Operators — writing one with the operator-sdk
- Admission webhooks — mutating and validating
- Cluster autoscaler and Karpenter
- Multi-cluster management — Argo CD ApplicationSets, Cluster API
- Kubernetes internals — API server, etcd, scheduler, kubelet

---

### FinOps & GreenOps

**Learn**
- Cloud cost allocation — tagging strategy, cost centres
- Reserved instances and savings plans
- Spot instance strategies — interruption handling
- Unit economics — cost per request, cost per user
- Carbon-aware scheduling — shift workloads to low-carbon regions/times
- Cloud Carbon Footprint tool

**Project:** Add cost and carbon reporting to your platform. Every deployment emits its estimated monthly cost and carbon footprint. Set budget alerts that block deploys exceeding thresholds.

---

### AIOps

**Learn**
- Alert correlation and noise reduction — Moogsoft, Dynatrace, Datadog AIOps
- Anomaly detection on metrics
- Root cause analysis automation
- ML-powered capacity forecasting
- Building custom anomaly detectors with Prophet or statsmodels

**Project:** Build a simple anomaly detector on your Prometheus metrics using Python. Alert when a metric deviates more than 2 standard deviations from the rolling mean. Deploy it as a sidecar in your cluster.

---

## Freedom — what it looks like

You have reached the destination when:

```
You can start from zero — a blank cloud account and a GitHub repo —
and build a production-grade platform that other engineers can
deploy to, monitor, secure, and scale without asking you for help.
```

Concretely:
- A new engineer joins and is shipping to prod on day one because your platform handles the rest
- You define SLOs and the system enforces them automatically
- A security vulnerability is detected, triaged, and patched without a human filing a ticket
- Costs and carbon emissions are visible, attributed, and gated in CI
- You can do a full post-mortem and know exactly what happened and why

That is not a job title. It is a capability. And it's learnable.

---

## Suggested timeline

| Phase | Duration | Focus |
|---|---|---|
| 0 | 1 week | Setup + mindset |
| 1 | 5 weeks | Linux, networking, Git |
| 2 | 6 weeks | Docker, Kubernetes, IaC |
| 3 | 6 weeks | CI/CD, observability, GitOps |
| 4 | 5 weeks | DevSecOps, SecOps |
| 5 | 7 weeks | DataOps, MLOps, LLMOps |
| 6 | 10 weeks | Platform, advanced k8s, FinOps |
| **Total** | **~40 weeks** | **Zero to hero** |

40 weeks at ~10 hours/week = ~400 hours. That is the real cost. Spread it however you like.

---

## Certifications worth getting (in order)

1. **Linux Foundation — LFCS** (Linux Certified Sysadmin) — proves Phase 1
2. **CKA** (Certified Kubernetes Administrator) — proves Phase 2
3. **CKS** (Certified Kubernetes Security Specialist) — proves Phase 4
4. **AWS/GCP/Azure Solutions Architect Associate** — proves Phase 2–3 on cloud
5. **Terraform Associate** — proves IaC skills
6. **Google Cloud Professional MLOps Engineer** — proves Phase 5

Certs are not the goal. They are proof of work that opens doors.

---

## The daily habit

```
30 minutes reading docs or a book chapter
30 minutes building or breaking something in a terminal
5 minutes writing down what you learned
```

That's it. 65 minutes a day beats a 10-hour weekend binge every time.

---

## Community

- [DevOps subreddit](https://reddit.com/r/devops)
- [CNCF Slack](https://slack.cncf.io) — Kubernetes, observability, security channels
- [Platform Engineering community](https://platformengineering.org/slack-rd)
- [MLOps community](https://mlops.community)
- [LLMOps Discord](https://discord.gg/llmops) — emerging, fast-moving

---

## License

MIT © ops-landscape
