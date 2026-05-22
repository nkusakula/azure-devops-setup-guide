# 3. Azure Boards (Work Tracking)

[← Back to Home](../README.md) | [Previous: Security & Permissions](02-security-permissions.md) | [Next: Azure Repos →](04-azure-repos.md)

---

## Boards Overview

Azure Boards provides rich work tracking with Kanban boards, backlogs, sprint planning, queries, and delivery plans.

📖 [What is Azure Boards? — Microsoft Learn](https://learn.microsoft.com/azure/devops/boards/get-started/what-is-azure-boards?view=azure-devops)

---

## Work Item Hierarchy

```
Epic
 └── Feature
      └── User Story / PBI / Requirement
           └── Task
```

| Process | Level 1 | Level 2 | Level 3 | Level 4 |
|---------|---------|---------|---------|---------|
| **Basic** | Epic | Issue | Task | — |
| **Agile** | Epic | Feature | User Story | Task |
| **Scrum** | Epic | Feature | Product Backlog Item | Task |
| **CMMI** | Epic | Feature | Requirement | Task |

---

## Area Paths (Team Ownership)

Area Paths define team ownership of work items.

```bash
# Create area paths
az boards area project create --name "Platform"
az boards area project create --name "Platform\Backend"
az boards area project create --name "Platform\Frontend"
```

| Pattern | Use Case |
|---------|----------|
| Flat | Small team, single product |
| Hierarchical | Multiple teams or components |
| Feature-based | Feature teams owning cross-cutting areas |

📖 [Define area paths — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/settings/set-area-paths?view=azure-devops)

---

## Iteration Paths (Sprints)

```bash
# Create sprints with dates
az boards iteration project create --name "Sprint 1" --start-date "2025-01-06" --finish-date "2025-01-17"
az boards iteration project create --name "Sprint 2" --start-date "2025-01-20" --finish-date "2025-01-31"
```

> **Tip:** Configure team iterations under **Project Settings** → **Team Configuration** → **Iterations**.

📖 [Define iteration paths (sprints) — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/settings/set-iteration-paths-sprints?view=azure-devops)

---

## Kanban Board Configuration

Key settings for your board:

| Setting | Location |
|---------|----------|
| **Columns** | Board settings → Columns (map to workflow states) |
| **Swimlanes** | Board settings → Swimlanes (Expedite, etc.) |
| **WIP Limits** | Column settings → Set max items |
| **Card fields** | Board settings → Fields (show assignee, effort, tags) |
| **Card styles** | Board settings → Styles (color by priority, tag, etc.) |
| **Definition of Done** | Column settings → Definition of Done |

📖 [Customize Kanban boards — Microsoft Learn](https://learn.microsoft.com/azure/devops/boards/boards/customize-cards?view=azure-devops)

---

## Queries & Charts

### Query Types

| Type | Description |
|------|-------------|
| **Flat list** | Simple list of matching work items |
| **Tree of work items** | Parent/child hierarchy |
| **Direct links** | Show items with specified link relationships |

### Useful Starter Queries

```
// Active bugs assigned to me
[Assigned To] = @Me AND [State] = "Active" AND [Work Item Type] = "Bug"

// Items changed in last 7 days
[Changed Date] >= @Today - 7

// Unparented user stories
[Work Item Type] = "User Story" AND [Parent] = ""
```

📖 [Use queries — Microsoft Learn](https://learn.microsoft.com/azure/devops/boards/queries/using-queries?view=azure-devops)

---

## Delivery Plans

Delivery Plans show a timeline view of work across multiple teams and iterations.

1. Install the **Delivery Plans** extension (now built-in for Azure DevOps Services)
2. **Boards** → **Delivery Plans** → **New Plan**
3. Add teams and backlogs you want to visualize
4. Configure field criteria, markers, and milestones

📖 [Review team Delivery Plans — Microsoft Learn](https://learn.microsoft.com/azure/devops/boards/plans/review-team-plans?view=azure-devops)

---

## Process Customization

For inherited processes (cloud), you can customize:

- Add/modify work item types
- Add custom fields
- Modify workflow states
- Add custom rules (auto-assign, required fields)
- Create custom picklist values
- Customize the backlog and board levels

> **Note:** Hosted XML and XML processes are legacy. Use **Inherited** processes for Azure DevOps Services.

📖 [Customize a process — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/settings/work/customize-process?view=azure-devops)

---

## GitHub Integration

If you use GitHub for repos but Azure Boards for work tracking:

- **AB#{ID}** in commit messages auto-links to work items
- Install the [Azure Boards App for GitHub](https://github.com/marketplace/azure-boards)
- Configure bi-directional linking

📖 [Azure Boards & GitHub integration — Microsoft Learn](https://learn.microsoft.com/azure/devops/boards/github/?view=azure-devops)

---

[← Back to Home](../README.md) | [Previous: Security & Permissions](02-security-permissions.md) | [Next: Azure Repos →](04-azure-repos.md)
