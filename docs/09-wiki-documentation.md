# 9. Wiki & Documentation

[← Back to Home](../README.md) | [Previous: Advanced Security](08-advanced-security.md) | [Next: Service Connections →](10-service-connections.md)

---

## Overview

Azure DevOps Wiki lets teams maintain documentation alongside their code, with Markdown support, revision history, and access control.

📖 [About wikis — Microsoft Learn](https://learn.microsoft.com/azure/devops/project/wiki/wiki-readme-permissions?view=azure-devops)

---

## Wiki Types

| Type | Description | Best For |
|------|-------------|----------|
| **Provisioned Wiki** | Managed by Azure DevOps; edit via web portal | Team documentation, onboarding, processes |
| **Published Code Wiki** | Maps a folder in a Git repo as a wiki | Developer docs that live with code |

> **Tip:** You can have one provisioned wiki and multiple published code wikis per project.

---

## Create a Wiki

### Provisioned Wiki (Web Portal)

1. Navigate to **Overview** → **Wiki**
2. Click **Create project wiki**
3. Start adding pages immediately

### Provisioned Wiki (CLI)

```bash
# Create a provisioned wiki
az devops wiki create \
  --name "Team Wiki" \
  --type projectWiki \
  --org https://dev.azure.com/MyOrg \
  --project "MyProject"
```

### Published Code Wiki

```bash
# Publish a folder from a repo as a wiki
az devops wiki create \
  --name "API Docs" \
  --type codewiki \
  --repository "my-repo" \
  --mapped-path "/docs" \
  --branch main \
  --org https://dev.azure.com/MyOrg \
  --project "MyProject"
```

📖 [Publish a Git repo to a wiki — Microsoft Learn](https://learn.microsoft.com/azure/devops/project/wiki/publish-repo-to-wiki?view=azure-devops)

---

## Wiki Page Structure

```
Wiki Root
  ├── Home.md                    (landing page)
  ├── Getting-Started.md
  ├── Architecture/
  │   ├── Overview.md
  │   └── Diagrams.md
  ├── API/
  │   ├── Authentication.md
  │   └── Endpoints.md
  └── .order                     (controls page order)
```

### Page Ordering (`.order` file)

```
Home
Getting-Started
Architecture
API
```

---

## Markdown Features

Azure DevOps Wiki supports extended Markdown:

| Feature | Syntax |
|---------|--------|
| **Table of Contents** | `[[_TOC_]]` |
| **Sub-pages link** | `[[_TOSP_]]` (table of sub-pages) |
| **Wiki page link** | `[Link Text](/Page-Name)` |
| **Work item link** | `#123` or `AB#123` |
| **Mermaid diagrams** | ` ```mermaid ` code blocks |
| **LaTeX math** | `$formula$` or `$$block$$` |
| **Collapsible sections** | HTML `<details>` tags |
| **Embedded video** | `::: video` syntax |

### Mermaid Diagram Example

````markdown
```mermaid
graph LR
    A[Developer] --> B[Pull Request]
    B --> C{Review}
    C -->|Approved| D[Merge to main]
    C -->|Changes Requested| A
    D --> E[CI/CD Pipeline]
    E --> F[Production]
```
````

---

## Wiki Permissions

| Role | Provisioned Wiki | Code Wiki |
|------|------------------|-----------|
| **Read** | Readers, Contributors, Admins | Repo readers |
| **Contribute (edit)** | Contributors, Admins | Repo contributors |
| **Manage** | Project Admins | Repo admins |

### Set Permissions

1. **Wiki** → **More options (⋯)** → **Wiki security**
2. Add users/groups and assign Read/Contribute/Manage

---

## Best Practices

| Practice | Details |
|----------|---------|
| Use provisioned wiki for processes | Onboarding, team agreements, runbooks |
| Use code wiki for developer docs | API docs, architecture decisions (ADRs) |
| Include a `[[_TOC_]]` on long pages | Improves navigation |
| Use Mermaid for architecture diagrams | Version-controlled, no external tooling |
| Set up wiki notifications | Get alerted when pages change |
| Link wiki pages to work items | Traceability between docs and tasks |
| Review wiki during sprint retrospectives | Keep documentation current |

---

## Manage Wikis via CLI

```bash
# List all wikis in a project
az devops wiki list --org https://dev.azure.com/MyOrg --project "MyProject"

# Delete a wiki
az devops wiki delete --wiki "Old Wiki" --org https://dev.azure.com/MyOrg --project "MyProject"

# Show wiki details
az devops wiki show --wiki "Team Wiki" --org https://dev.azure.com/MyOrg --project "MyProject"
```

📖 [az devops wiki — Microsoft Learn](https://learn.microsoft.com/cli/azure/devops/wiki?view=azure-cli-latest)

---

[← Back to Home](../README.md) | [Previous: Advanced Security](08-advanced-security.md) | [Next: Service Connections →](10-service-connections.md)
