# 1. Organization & Project Setup

[← Back to Home](../README.md) | [Next: Users, Security & Permissions →](02-security-permissions.md)

---

## Create Your Organization

1. Go to [https://dev.azure.com](https://dev.azure.com) and sign in with a Microsoft account or work/school account.
2. Select **New organization** (or accept the default if prompted).
3. Choose a **Region** (data residency) — this **cannot be changed** later.
4. Name your organization (becomes `https://dev.azure.com/{org-name}`).

> **Tip:** Use your company name or abbreviation. Organization names are globally unique.

📖 [Create an organization — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/accounts/create-organization?view=azure-devops)

---

## Organization Structure Best Practices

| Scope | Purpose | Example |
|-------|---------|---------|
| **Organization** | Top-level container; billing, policies, Entra ID | `Contoso` |
| **Project** | Logical boundary for work items, repos, pipelines | `Platform-Services` |
| **Team** | Sub-division within a project; owns a backlog | `Backend Team` |

### Single vs. Multiple Projects

| Approach | When to Use |
|----------|-------------|
| **Single project** | Tight collaboration, shared backlogs/repos, smaller orgs |
| **Multiple projects** | Regulatory isolation, different access levels, independent products |

📖 [Plan your organizational structure — Microsoft Learn](https://learn.microsoft.com/azure/devops/user-guide/plan-your-azure-devops-org-structure?view=azure-devops)

---

## Create a Project

```bash
az devops project create \
  --name "MyProject" \
  --process "Agile" \
  --source-control git \
  --visibility private \
  --org https://dev.azure.com/MyOrg
```

### Process Templates

| Template | Best For | Work Item Types |
|----------|----------|-----------------|
| **Basic** | Simplest tracking | Epic, Issue, Task |
| **Agile** | Agile/Scrum-like teams | Epic, Feature, User Story, Task, Bug |
| **Scrum** | Pure Scrum teams | Epic, Feature, Product Backlog Item, Task, Bug |
| **CMMI** | Formal/regulated industries | Epic, Feature, Requirement, Task, Bug, Change Request, Risk, Review |

> **Important:** You can change a project's process template after creation, but migration between templates has constraints.

📖 [Choose a process — Microsoft Learn](https://learn.microsoft.com/azure/devops/boards/work-items/guidance/choose-process?view=azure-devops)

---

## Connect Microsoft Entra ID (Azure AD)

Connecting Entra ID enables:
- Single sign-on (SSO)
- Conditional Access policies (MFA, device compliance)
- Group-based access assignment
- Guest user (B2B) collaboration

**Steps:**
1. **Organization Settings** → **Microsoft Entra** → **Connect directory**
2. Choose your Entra ID tenant
3. Map existing users to Entra ID identities

📖 [Connect to Microsoft Entra ID — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/accounts/connect-organization-to-azure-ad?view=azure-devops)

---

## Organization Settings Checklist

| Setting | Recommendation |
|---------|----------------|
| **Policies** → External guest access | Disable unless needed |
| **Policies** → Allow public projects | Disable for enterprises |
| **Policies** → SSH authentication | Enable for Git SSH access |
| **Policies** → Third-party OAuth | Review per compliance needs |
| **Security** → Project Collection Administrators | Limit membership |
| **Billing** | Link an Azure subscription |
| **Extensions** | Audit installed extensions quarterly |
| **Audit** → Auditing | Enable audit streams (required for compliance) |

📖 [Organization settings overview — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/settings/about-settings?view=azure-devops)

---

## Project Settings Checklist

After project creation:

1. Set project description and avatar
2. Configure Area Paths (team structure)
3. Configure Iteration Paths (sprints)
4. Set Team configuration (default area + iterations)
5. Configure project-level notifications
6. Set retention policies for pipelines and test results

---

[← Back to Home](../README.md) | [Next: Users, Security & Permissions →](02-security-permissions.md)
