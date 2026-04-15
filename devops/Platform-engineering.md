# Platform Engineering

> Build an Internal Developer Platform (IDP) so every team can self-serve infrastructure, CI/CD, and observability without filing a ticket.

---

## The core idea

```
Without platform engineering:
  Developer → files Jira ticket → waits 2 weeks → ops team creates infra

With platform engineering:
  Developer → fills a form in Backstage → infra created in 5 minutes
  
The platform team builds the "paved road."
Other teams drive on it.
```

## Key components of an IDP

```
1. Software catalog        — inventory of all services, teams, APIs (Backstage)
2. Self-service templates  — scaffolder creates new services pre-wired with CI/CD
3. Environments on demand  — spin up preview environments per PR
4. Unified observability   — every service gets dashboards by default
5. Internal docs           — TechDocs in Backstage
6. Golden paths            — opinionated, supported ways to do common things
```

## Backstage — beginner

```bash
npx @backstage/create-app@latest
cd my-backstage && yarn dev
# Open http://localhost:3000
```

```yaml
# catalog-info.yaml — register a service
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: myapp
  description: The main API service
  tags: [nodejs, api]
  links:
    - url: https://grafana.example.com/d/myapp
      title: Dashboard
    - url: https://github.com/org/myapp
      title: GitHub
spec:
  type: service
  lifecycle: production
  owner: team-platform
  system: payments
```

## Scaffolder template

```yaml
# Create a new service with CI/CD pre-wired
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: node-service
  title: Node.js microservice
spec:
  parameters:
    - title: Service info
      properties:
        name:
          type: string
        owner:
          type: string

  steps:
    - id: fetch
      action: fetch:template
      input:
        url: ./skeleton
        values:
          name: ${{ parameters.name }}

    - id: publish
      action: publish:github
      input:
        repoUrl: github.com?repo=${{ parameters.name }}&owner=org

    - id: register
      action: catalog:register
      input:
        repoContentsUrl: ${{ steps.publish.output.repoContentsUrl }}
```

## Platform as product

```
Treat developers as customers:
- Measure developer productivity (DORA metrics, SPACE framework)
- Run regular developer experience surveys
- Have a public roadmap for the platform
- Provide SLAs for the platform itself
- Dogfood — the platform team uses its own platform
```

## Resources

| Resource | Level |
|---|---|
| [Backstage docs](https://backstage.io/docs) | All |
| [Platform Engineering community](https://platformengineering.org) | All |
| [Team Topologies](https://teamtopologies.com) | Book |
| [CNCF Platforms white paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) | Advanced |
