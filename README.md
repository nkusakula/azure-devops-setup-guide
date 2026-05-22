# Azure DevOps — Complete Setup Guide

[![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?logo=azuredevops&logoColor=white)](https://dev.azure.com)
[![Documentation](https://img.shields.io/badge/Docs-Microsoft%20Learn-blue)](https://learn.microsoft.com/azure/devops/?view=azure-devops)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **A comprehensive, battle-tested reference for setting up Azure DevOps from scratch — with direct links to official Microsoft documentation at every step.**

---

## Who Is This For?

- Teams adopting Azure DevOps for the first time
- Engineering leads setting up organizations and projects
- DevOps engineers configuring CI/CD, security, and governance
- Architects planning multi-team, multi-project structures

---

## Quick Navigation

| # | Topic | Description |
|---|-------|-------------|
| 1 | [Organization & Project Setup](docs/01-organization-project-setup.md) | Create your org, choose process templates, plan structure |
| 2 | [Users, Security & Permissions](docs/02-security-permissions.md) | Access levels, Entra ID, security groups, RBAC |
| 3 | [Azure Boards (Work Tracking)](docs/03-azure-boards.md) | Backlogs, sprints, Kanban, queries, delivery plans |
| 4 | [Azure Repos (Source Control)](docs/04-azure-repos.md) | Git setup, branching strategies, branch policies, PRs |
| 5 | [Azure Pipelines (CI/CD)](docs/05-azure-pipelines.md) | YAML pipelines, templates, environments, approvals |
| 6 | [Azure Artifacts (Packages)](docs/06-azure-artifacts.md) | Feeds, upstream sources, package types, retention |
| 7 | [Azure Test Plans](docs/07-azure-test-plans.md) | Manual testing, exploratory testing, configurations |
| 8 | [GitHub Advanced Security for Azure DevOps](docs/08-advanced-security.md) | Secret scanning, code scanning (CodeQL), dependency scanning |
| 9 | [Wiki & Documentation](docs/09-wiki-documentation.md) | Provisioned wikis, code-as-wiki, Markdown guidance |
| 10 | [Service Connections & Integrations](docs/10-service-connections.md) | Workload Identity Federation, managed identity, service hooks |
| 11 | [Notifications & Collaboration](docs/11-notifications-collaboration.md) | Email alerts, Teams/Slack integration, service hooks |
| 12 | [Dashboards & Analytics](docs/12-dashboards-analytics.md) | Widgets, Analytics service, Power BI, pipeline reports |
| 13 | [Automation & CLI](docs/13-automation-cli.md) | Azure DevOps CLI, REST API, PowerShell bootstrap scripts |
| 14 | [Migration (Server to Cloud)](docs/14-migration.md) | Data Migration Tool, manual migration, API-based migration |
| 15 | [Best Practices & Governance](docs/15-best-practices-governance.md) | Security hardening, naming conventions, team topology |
| 16 | [Pricing & Licensing](docs/16-pricing-licensing.md) | Access levels, parallel jobs, artifacts storage, VS subscribers |

---

## Quick-Start Checklist

Use this as a high-level checklist for a new Azure DevOps setup:

```
[ ] 1. Create organization at https://dev.azure.com
[ ] 2. Connect Microsoft Entra ID (Azure AD)
[ ] 3. Create project(s) with appropriate process template
[ ] 4. Configure security groups and access levels
[ ] 5. Set up repositories with branch policies
[ ] 6. Create CI/CD pipelines (YAML)
[ ] 7. Configure service connections (Workload Identity Federation)
[ ] 8. Set up environments with approval gates
[ ] 9. Enable GitHub Advanced Security (secret + code scanning)
[ ] 10. Create team dashboards and notifications
[ ] 11. Set up Azure Artifacts feeds
[ ] 12. Provision project wiki
[ ] 13. Configure audit logging and compliance
```

---

## Bootstrap Script

Get started quickly with this PowerShell script:

```powershell
# Prerequisites: Azure CLI + azure-devops extension, logged in
# Install: winget install Microsoft.AzureCLI
# Extension: az extension add --name azure-devops
# Login: az login

$org = "https://dev.azure.com/YOUR_ORG"
$project = "MyProject"
$process = "Agile"  # Options: Basic, Agile, Scrum, CMMI

# Create project
az devops project create --name $project --process $process --source-control git --org $org

# Set defaults
az devops configure --defaults organization=$org project=$project

# Create repos
@("app-backend", "app-frontend", "infrastructure", "shared-pipelines") | ForEach-Object {
    az repos create --name $_
}

# Create sprint iterations
1..6 | ForEach-Object { az boards iteration project create --name "Sprint $_" }

# Create area paths for teams
@("Platform", "Frontend", "Backend", "QA") | ForEach-Object {
    az boards area project create --name $_
}

Write-Host "Project '$project' bootstrapped successfully!"
```

---

## Official Resources

| Resource | Link |
|----------|------|
| Azure DevOps Documentation | [learn.microsoft.com/azure/devops](https://learn.microsoft.com/azure/devops/?view=azure-devops) |
| Azure DevOps Blog | [devblogs.microsoft.com/devops](https://devblogs.microsoft.com/devops/) |
| Release Notes & Roadmap | [learn.microsoft.com/azure/devops/release-notes](https://learn.microsoft.com/azure/devops/release-notes/) |
| MS Learn Training Paths | [learn.microsoft.com/training](https://learn.microsoft.com/training/browse/?products=azure-devops) |
| REST API Reference | [learn.microsoft.com/rest/api/azure/devops](https://learn.microsoft.com/rest/api/azure/devops/) |
| Marketplace Extensions | [marketplace.visualstudio.com](https://marketplace.visualstudio.com/azuredevops) |
| Azure DevOps MCP Server (AI) | [MCP Server Overview](https://learn.microsoft.com/azure/devops/mcp-server/mcp-server-overview?view=azure-devops) |
| Pricing Calculator | [azure.microsoft.com/pricing](https://azure.microsoft.com/pricing/details/devops/azure-devops-services/) |
| Stack Overflow | [stackoverflow.com/azure-devops](https://stackoverflow.com/questions/tagged/azure-devops) |

---

## Contributing

Found something outdated or want to add a section? PRs are welcome! Please keep links pointed to official Microsoft documentation.

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

*Last updated: May 2026*
