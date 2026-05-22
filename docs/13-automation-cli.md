# 13. Automation & CLI

[← Back to Home](../README.md) | [Previous: Dashboards & Analytics](12-dashboards-analytics.md) | [Next: Migration to Azure DevOps →](14-migration.md)

---

## Overview

Automate Azure DevOps management with the `az devops` CLI extension, REST APIs, and PowerShell scripts.

📖 [Azure DevOps CLI — Microsoft Learn](https://learn.microsoft.com/azure/devops/cli/?view=azure-devops)

---

## Azure DevOps CLI Setup

### Install

```bash
# Install Azure CLI (if not installed)
winget install Microsoft.AzureCLI

# Add the Azure DevOps extension
az extension add --name azure-devops

# Verify installation
az devops --help
```

### Authenticate

```bash
# Interactive login
az login

# Set default organization and project
az devops configure --defaults organization=https://dev.azure.com/MyOrg project=MyProject

# Or use a PAT (non-interactive)
$env:AZURE_DEVOPS_EXT_PAT = "your-personal-access-token"
```

---

## Common CLI Commands

### Organizations & Projects

```bash
# List projects
az devops project list --output table

# Create a project
az devops project create --name "NewProject" --process Agile --source-control git --visibility private

# Show project details
az devops project show --project "MyProject"
```

### Repos

```bash
# List repos
az repos list --output table

# Create a repo
az repos create --name "new-service"

# Create a branch
az repos ref create --name "refs/heads/feature/my-feature" --object-id <commit-sha> --repository "my-repo"

# Create a pull request
az repos pr create --title "Add login feature" --source-branch feature/login --target-branch main --repository "my-repo"

# List open PRs
az repos pr list --status active --output table
```

### Pipelines

```bash
# List pipelines
az pipelines list --output table

# Run a pipeline
az pipelines run --name "CI-Pipeline" --branch main

# Show a specific run
az pipelines runs show --id 1234

# List runs for a pipeline
az pipelines runs list --pipeline-ids 56 --output table
```

### Boards / Work Items

```bash
# Create a work item
az boards work-item create --type "User Story" --title "Implement search" --assigned-to "user@example.com"

# Update a work item
az boards work-item update --id 123 --state "Active" --discussion "Starting work on this"

# Query work items (WIQL)
az boards query --wiql "SELECT [System.Id], [System.Title] FROM WorkItems WHERE [System.State] = 'Active' AND [System.AssignedTo] = @Me"
```

### Artifacts

```bash
# List feeds
az artifacts feed list --output table

# Create a feed
az artifacts feed create --name "shared-packages" --visibility organization
```

---

## REST API

The Azure DevOps REST API provides full programmatic access to all services.

### Base URL Pattern

```
https://dev.azure.com/{organization}/{project}/_apis/{area}/{resource}?api-version=7.1
```

### Authentication

```bash
# Using PAT (Base64 encoded)
$pat = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$env:AZURE_DEVOPS_EXT_PAT"))
$headers = @{ Authorization = "Basic $pat" }

# Using az CLI token
$token = az account get-access-token --resource "499b84ac-1321-427f-aa17-267ca6975798" --query accessToken -o tsv
$headers = @{ Authorization = "Bearer $token" }
```

### Common API Calls (PowerShell)

```powershell
$org = "https://dev.azure.com/MyOrg"
$project = "MyProject"
$apiVersion = "api-version=7.1"

# List all projects
Invoke-RestMethod -Uri "$org/_apis/projects?$apiVersion" -Headers $headers

# Get a work item
Invoke-RestMethod -Uri "$org/$project/_apis/wit/workitems/123?$apiVersion" -Headers $headers

# Create a work item
$body = @(
    @{ op = "add"; path = "/fields/System.Title"; value = "New task" }
    @{ op = "add"; path = "/fields/System.WorkItemType"; value = "Task" }
) | ConvertTo-Json
Invoke-RestMethod -Uri "$org/$project/_apis/wit/workitems/`$Task?$apiVersion" `
  -Method POST -Headers ($headers + @{ "Content-Type" = "application/json-patch+json" }) -Body $body

# Trigger a pipeline run
$body = @{ definition = @{ id = 56 }; sourceBranch = "refs/heads/main" } | ConvertTo-Json
Invoke-RestMethod -Uri "$org/$project/_apis/build/builds?$apiVersion" `
  -Method POST -Headers ($headers + @{ "Content-Type" = "application/json" }) -Body $body
```

📖 [Azure DevOps REST API — Microsoft Learn](https://learn.microsoft.com/rest/api/azure/devops/?view=azure-devops-rest-7.1)

---

## PowerShell Automation Examples

### Bulk Create Work Items from CSV

```powershell
$csv = Import-Csv "./work-items.csv"
foreach ($item in $csv) {
    az boards work-item create `
      --type $item.Type `
      --title $item.Title `
      --assigned-to $item.AssignedTo `
      --area $item.AreaPath `
      --iteration $item.IterationPath
}
```

### Export All Repos to Local

```powershell
$repos = az repos list --query "[].{name:name, remoteUrl:remoteUrl}" | ConvertFrom-Json
foreach ($repo in $repos) {
    git clone $repo.remoteUrl "./$($repo.name)"
}
```

### Enforce Branch Policy Across All Repos

```powershell
$repos = az repos list --query "[].id" -o tsv
foreach ($repoId in $repos) {
    az repos policy approver-count create `
      --repository-id $repoId `
      --branch main `
      --minimum-approver-count 2 `
      --creator-vote-counts false `
      --allow-downvotes false `
      --reset-on-source-push true `
      --blocking true `
      --enabled true
}
```

---

## Useful Invocations

| Task | Command |
|------|---------|
| Who am I? | `az devops user show --user "me"` |
| List all teams | `az devops team list --output table` |
| Show build logs | `az pipelines runs show --id 1234 --open` |
| Open in browser | `az devops project show --project X --open` |
| Output as JSON | Add `--output json` to any command |
| JMESPath filter | `--query "[?state=='active']"` |

---

[← Back to Home](../README.md) | [Previous: Dashboards & Analytics](12-dashboards-analytics.md) | [Next: Migration to Azure DevOps →](14-migration.md)
