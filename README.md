# ops-landscape

A reference guide to modern Ops disciplines — DevOps, Platform Engineering, SRE, DevSecOps, MLOps, LLMOps, DataOps, FinOps, AIOps, GitOps, and GreenOps.

---

## What is this?

The "Ops" universe has exploded. New disciplines emerge faster than most teams can track, and the overlaps between them are genuinely confusing. This repo is a structured, opinionated map of what each discipline means, how they relate to each other, and when you actually need them.

---

## Disciplines covered

### Software delivery

| Discipline | Focus | Builds on |
|---|---|---|
| **DevOps** | Unify dev and ops teams, ship faster and more reliably | — |
| **Platform Engineering** | Build internal developer platforms so teams self-serve infra | DevOps |
| **GitOps** | Git as the single source of truth for infra and app config | DevOps |

### Security & reliability

| Discipline | Focus | Builds on |
|---|---|---|
| **DevSecOps** | Bake security into the SDLC — shift left | DevOps |
| **SecOps** | Detect and respond to threats in running systems | — |
| **SRE** | Apply software engineering to reliability — SLOs, error budgets, toil reduction | DevOps |

### AI & data

| Discipline | Focus | Builds on |
|---|---|---|
| **DataOps** | Reliable, tested, versioned data pipelines | DevOps |
| **MLOps** | Train, deploy, and monitor ML models in production | DevOps + DataOps |
| **LLMOps** | Operate apps built on top of large language models | MLOps |

### Business, cost & governance

| Discipline | Focus | Builds on |
|---|---|---|
| **FinOps** | Cloud cost visibility, accountability, and optimisation | — |
| **AIOps** | Use ML to detect anomalies, correlate alerts, predict failures | DevOps + MLOps |
| **GreenOps** | Reduce the carbon footprint of cloud and software | FinOps |

---

## How they relate
### Discipline hierarchy

```
DevOps
├── Platform Engineering   (DevOps at scale — internal platforms)
├── GitOps                 (DevOps pattern — Git as source of truth)
├── DevSecOps              (security shifted left into the SDLC)
├── SRE                    (reliability as software engineering)
└── DataOps
    └── MLOps
        └── LLMOps         (MLOps specialised for large language models)

Cross-cutting (span all of the above)
├── SecOps                 (runtime detection and response)
├── FinOps                 (cloud cost management)
├── AIOps                  (ML-assisted observability)
└── GreenOps               (carbon-aware engineering)
```

---

### Repo structure
```
ops-landscape/
├── README.md
├── LEARN.md               zero-to-hero roadmap
├── LICENSE
│
├── foundation/            the layer everything runs on
│   ├── Linux.md
│   ├── Networking.md
│   ├── Git.md
│   ├── Docker.md
│   ├── Kubernetes.md
│   ├── IaC.md             Terraform + Ansible
│   └── Shell-scripting.md
│
├── devops/                delivery practices
│   ├── DevOps.md
│   ├── CI-CD.md
│   ├── GitOps.md
│   ├── Observability.md
│   ├── SRE.md
│   └── Platform-engineering.md
│
├── security/              security at every layer
│   ├── DevSecOps.md
│   ├── SecOps.md
│   └── Zero-trust.md
│
├── ai-data/               the ML and data stack
│   ├── DataOps.md
│   ├── MLOps.md
│   └── LLMOps.md
│
└── cross-cutting/         spans all disciplines
    ├── FinOps.md
    ├── AIOps.md
    └── GreenOps.md
```

---

## Key distinctions worth knowing

**DevSecOps vs SecOps** — DevSecOps is about *building* security in (SAST, DAST, secrets scanning in CI). SecOps is about *detecting and responding* at runtime (SOC, SIEM, incident response). Both matter at different stages.

**SRE vs DevOps** — DevOps is a culture and set of practices. SRE is Google's opinionated implementation of that culture, with specific mechanisms: SLIs, SLOs, error budgets, and a mandate to reduce toil via automation.

**MLOps vs LLMOps** — MLOps covers the full model lifecycle (training, feature engineering, serving). LLMOps is a subset for teams consuming LLMs via API — the focus shifts to prompt versioning, RAG pipelines, evals, and token cost tracking rather than GPU clusters.

**AIOps vs MLOps** — MLOps is about operating ML models *you build*. AIOps uses ML *as a tool* to make your operations smarter (alert correlation, anomaly detection, root cause analysis).

---

## Contributing

Corrections, additions, and new disciplines welcome. Open an issue or PR.

---

## License

MIT © ops-landscape
