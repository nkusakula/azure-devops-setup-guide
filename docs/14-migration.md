# 14. Migration to Azure DevOps

[← Back to Home](../README.md) | [Previous: Automation & CLI](13-automation-cli.md) | [Next: Best Practices & Governance →](15-best-practices-governance.md)

---

## Overview

Migrate from Azure DevOps Server (on-premises) to Azure DevOps Services (cloud) using the Data Migration Tool, or import work from other platforms.

📖 [Migration overview — Microsoft Learn](https://learn.microsoft.com/azure/devops/migrate/migration-overview?view=azure-devops)

---

## Migration Paths

| Source | Target | Method |
|--------|--------|--------|
| **Azure DevOps Server** | Azure DevOps Services | Data Migration Tool (full fidelity) |
| **TFS 2015+** | Azure DevOps Services | Data Migration Tool (upgrade TFS first) |
| **GitHub / GitLab** | Azure DevOps Repos | Git import or `az repos import` |
| **Jira** | Azure DevOps Boards | Third-party tools or REST API |
| **Jenkins** | Azure Pipelines | Recreate pipelines (YAML) |
| **Other systems** | Azure DevOps | REST API + CSV import |

---

## Data Migration Tool (Server → Services)

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Source version** | Azure DevOps Server 2019+ or TFS 2018 Update 2+ |
| **Entra ID tenant** | Organization must be backed by Entra ID |
| **Identity mapping** | All users must be mapped to Entra ID identities |
| **Collection size** | Recommended < 150 GB (larger possible with support) |
| **Network** | High-bandwidth connection to Azure |

### What Gets Migrated

| Included | Not Included |
|----------|--------------|
| ✅ Source code (Git & TFVC) | ❌ Build/release definitions |
| ✅ Work items + full history | ❌ Agent pools & configurations |
| ✅ Work item attachments | ❌ Service connections |
| ✅ Area & iteration paths | ❌ Extensions & marketplace apps |
| ✅ Shelvesets (TFVC) | ❌ Notification subscriptions |
| ✅ Team settings | ❌ Dashboards |
| ✅ Security permissions | ❌ Analytics views |
| ✅ Wiki | ❌ Deployment groups |

### Migration Process

```
1. Validate → 2. Generate migration files → 3. Prepare identity map
→ 4. Dry run (optional) → 5. Import → 6. Post-migration validation
```

#### Step 1: Validate Collection

```bash
# Download the Data Migration Tool
# Run validation against the collection
Migrator validate /collection:http://tfs-server:8080/tfs/DefaultCollection /tenantDomainName:mycompany.onmicrosoft.com
```

#### Step 2: Generate Migration Specification

```bash
Migrator prepare /collection:http://tfs-server:8080/tfs/DefaultCollection /tenantDomainName:mycompany.onmicrosoft.com
```

This creates `import.json` and `IdentityMapLog.csv`.

#### Step 3: Map Identities

Edit `IdentityMapLog.csv` to map on-premises identities to Entra ID accounts:

```csv
Active Directory: DOMAIN\user1,user1@company.com,user1@company.com
Active Directory: DOMAIN\user2,user2@company.com,user2@company.com
```

#### Step 4: Run Import

```bash
# Via Azure DevOps organization settings → Import organization
# Upload import.json and mapped identity file
```

> **Important:** Each collection maps to exactly **one** Azure DevOps organization (1:1 mapping).

📖 [Data Migration Tool — Microsoft Learn](https://learn.microsoft.com/azure/devops/migrate/migration-import?view=azure-devops)

---

## Git Repository Import

### Import from URL (Portal)

1. **Repos** → **Import repository**
2. Select source type: **Git**
3. Enter clone URL
4. If private, provide credentials
5. Click **Import**

### Import via CLI

```bash
# Import a Git repository
az repos import create \
  --git-url "https://github.com/org/repo.git" \
  --repository "imported-repo" \
  --org https://dev.azure.com/MyOrg \
  --project "MyProject"
```

---

## Work Item Migration (from Other Platforms)

### Using CSV Import

1. Export work items from source as CSV
2. Format columns to match Azure DevOps fields:
   - `Work Item Type, Title, State, Assigned To, Area Path, Iteration Path, Description`
3. Navigate to **Queries** → **Import Work Items**
4. Upload CSV

### Using REST API (Programmatic)

```powershell
# Bulk create work items from another system
$items = Get-SourceSystemItems  # Your custom export function
foreach ($item in $items) {
    az boards work-item create `
      --type "User Story" `
      --title $item.Title `
      --description $item.Description `
      --assigned-to $item.Owner `
      --fields "Microsoft.VSTS.Common.Priority=$($item.Priority)"
}
```

---

## Post-Migration Checklist

| Task | Priority |
|------|----------|
| Verify all repos accessible | Critical |
| Validate work item history | Critical |
| Rebuild CI/CD pipelines | High |
| Recreate service connections | High |
| Re-establish branch policies | High |
| Set up agent pools | High |
| Configure notification subscriptions | Medium |
| Recreate dashboards | Medium |
| Install required extensions | Medium |
| Update external integrations (webhooks) | Medium |
| Conduct user acceptance testing | High |
| Decommission old server (after validation period) | Low |

---

## Third-Party Migration Tools

| Tool | Migrates |
|------|----------|
| **OpsHub** | Jira, ServiceNow, Rally → Azure DevOps |
| **Solidify** | Jira → Azure DevOps (full fidelity) |
| **Tasktop** | Multi-platform work item sync |

---

[← Back to Home](../README.md) | [Previous: Automation & CLI](13-automation-cli.md) | [Next: Best Practices & Governance →](15-best-practices-governance.md)
