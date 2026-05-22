# 15. Best Practices & Governance

[← Back to Home](../README.md) | [Previous: Migration to Azure DevOps](14-migration.md) | [Next: Pricing & Licensing →](16-pricing-licensing.md)

---

## Overview

Establish governance patterns, naming conventions, and organizational standards to keep Azure DevOps clean, secure, and scalable.

---

## Naming Conventions

### Organizations

| Pattern | Example |
|---------|---------|
| Company name | `contoso` |
| Company + division | `contoso-engineering` |

### Projects

| Pattern | Example | Use Case |
|---------|---------|----------|
| Product name | `web-platform` | Product-aligned teams |
| Team name | `platform-team` | Team-aligned structure |
| Service name | `payment-service` | Microservice architecture |

### Repositories

| Pattern | Example |
|---------|---------|
| Service name | `order-service` |
| Service + language | `order-service-dotnet` |
| Monorepo | `platform` (with folders per service) |

> **Rules:** Use lowercase, hyphens (not underscores), no special characters, keep it short but descriptive.

### Branches

| Type | Pattern | Example |
|------|---------|---------|
| Feature | `feature/<ticket-id>-<description>` | `feature/1234-add-search` |
| Bugfix | `bugfix/<ticket-id>-<description>` | `bugfix/5678-fix-null-ref` |
| Hotfix | `hotfix/<ticket-id>-<description>` | `hotfix/9012-patch-auth` |
| Release | `release/<version>` | `release/2.1.0` |

---

## Project Structure Patterns

### Single Project (Small Team)

```
Organization
└── Project (contains everything)
    ├── Repos (multiple repos)
    ├── Pipelines
    ├── Boards (single backlog)
    └── Artifacts
```

**Best for:** < 10 people, single product

### Multi-Project (Enterprise)

```
Organization
├── Platform Project
│   ├── Shared libraries repos
│   ├── Infrastructure pipelines
│   └── Platform backlog
├── Product A Project
│   ├── Product repos
│   ├── Product pipelines
│   └── Product backlog
└── Product B Project
    └── ...
```

**Best for:** Multiple teams, different release cadences, access isolation needed

---

## Security Governance

| Area | Recommendation |
|------|---------------|
| **Access levels** | Grant Basic only to active contributors; use Stakeholder for managers |
| **Group management** | Use Entra ID groups for membership; avoid direct user assignment |
| **PATs** | Enforce short expiration (90 days max), scope to minimum permissions |
| **Service connections** | Use Workload Identity Federation; restrict to specific pipelines |
| **Branch policies** | Require PRs, 2+ reviewers, linked work items, passing builds |
| **Audit log** | Review monthly; export to SIEM for compliance |
| **Admin count** | Minimize Project Collection Admins (< 5 per org) |

---

## Pipeline Governance

| Practice | Implementation |
|----------|---------------|
| Use YAML pipelines (not Classic) | Version-controlled, reviewable, testable |
| Store pipeline templates centrally | Shared repo with standardized stages |
| Require approvals for production | Environments with manual approval gates |
| Scan for secrets | Enable credential scanner task |
| Pin task versions | Use `@1` or `@2` — never `@latest` implicitly |
| Limit self-hosted agent scope | Dedicated pools per environment |
| Use variable groups for shared config | Link to Key Vault for secrets |

### Template Governance Pattern

```
shared-templates (repo)
├── stages/
│   ├── build.yml
│   ├── test.yml
│   └── deploy.yml
├── jobs/
│   ├── dotnet-build.yml
│   └── docker-build.yml
└── steps/
    ├── code-scan.yml
    └── publish-artifact.yml
```

Teams extend from these templates:

```yaml
resources:
  repositories:
    - repository: templates
      type: git
      name: shared-templates

extends:
  template: stages/build.yml@templates
  parameters:
    project: 'src/MyApp.csproj'
```

---

## Work Item Governance

| Practice | Details |
|----------|---------|
| Define "Definition of Done" | Documented per work item type |
| Require linked work items on PRs | Enforced via branch policy |
| Use area paths for ownership | Map to teams/services |
| Set iteration paths consistently | Align sprints across teams |
| Archive completed iterations | Keep boards clean |
| Use tags sparingly | Prefer fields over tags for filtering |

---

## Governance Checklist

### Monthly

- [ ] Review audit logs for unusual activity
- [ ] Check for stale PATs and service connections
- [ ] Review and trim admin permissions
- [ ] Ensure unused projects are disabled

### Quarterly

- [ ] Review access levels and licenses
- [ ] Validate branch policies across all repos
- [ ] Audit service connections (remove unused)
- [ ] Review pipeline security (protected resources)
- [ ] Check extension health and updates

### Annually

- [ ] Evaluate project structure (consolidate or split)
- [ ] Review process templates for customization debt
- [ ] Audit third-party extensions for compliance
- [ ] Update onboarding documentation
- [ ] Capacity planning (parallel jobs, storage, users)

---

[← Back to Home](../README.md) | [Previous: Migration to Azure DevOps](14-migration.md) | [Next: Pricing & Licensing →](16-pricing-licensing.md)
