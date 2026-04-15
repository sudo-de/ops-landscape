# DevOps

> A culture and set of practices that unify software development and operations. Ship faster, break less, recover quicker.

---

## The core ideas

```
CALMS framework:
C — Culture        — shared ownership, blameless post-mortems, psychological safety
A — Automation     — if you do it twice, automate it
L — Lean           — small batches, eliminate waste, fast feedback
M — Measurement    — measure everything, make decisions with data
S — Sharing        — share knowledge, tooling, and responsibility
```

## The Three Ways

```
1st Way — Flow          Left to right — accelerate delivery from dev to ops to customer
2nd Way — Feedback      Right to left — fast feedback loops from prod back to dev
3rd Way — Continual     Keep experimenting and learning
         Learning
```

## Key practices

| Practice | What it means |
|---|---|
| CI/CD | Every commit tested and deployable |
| Infrastructure as Code | Servers provisioned from code, not clicks |
| Monitoring & alerting | Know about problems before users do |
| Incident management | Defined process for when things break |
| Blameless post-mortems | Learn from failures without punishment |
| On-call rotation | Engineers who build it, run it |
| Feature flags | Decouple deploy from release |
| Trunk-based development | Short-lived branches, fast integration |

## DORA metrics — the scoreboard

```
Elite performers (top 25%):

Deployment Frequency     → Multiple times per day
Lead Time for Changes    → Less than 1 hour
Change Failure Rate      → 0–15%
Time to Restore          → Less than 1 hour
```

## Resources

| Resource | Type |
|---|---|
| [The Phoenix Project](https://itrevolution.com/product/the-phoenix-project/) | Novel |
| [Accelerate](https://itrevolution.com/product/accelerate/) | Research book |
| [Google SRE book](https://sre.google/sre-book/) | Free online |
| [DORA research](https://dora.dev) | Annual report |
