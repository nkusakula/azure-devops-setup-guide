# 12. Dashboards & Analytics

[← Back to Home](../README.md) | [Previous: Notifications & Collaboration](11-notifications-collaboration.md) | [Next: Automation & CLI →](13-automation-cli.md)

---

## Overview

Azure DevOps provides dashboards, the Analytics service, and Power BI integration for data-driven project insights.

📖 [About dashboards — Microsoft Learn](https://learn.microsoft.com/azure/devops/report/dashboards/overview?view=azure-devops)

---

## Dashboards

### Create a Dashboard

1. **Overview** → **Dashboards** → **New dashboard**
2. Name it (e.g., "Sprint Overview", "Release Health")
3. Choose **Project dashboard** (visible to all) or **Team dashboard** (team-specific)
4. Add widgets

### Essential Widgets

| Widget | Purpose |
|--------|---------|
| **Burndown** | Track work remaining vs. ideal trend |
| **Velocity** | Story points completed per sprint |
| **Cumulative Flow** | Visualize WIP and bottlenecks |
| **Query Results** | Display work items matching a query |
| **Build History** | Recent build pass/fail |
| **Release Pipeline Overview** | Deployment status across stages |
| **Test Results Trend** | Pass rate over time |
| **Pull Request** | Open PRs needing review |
| **Code Coverage** | Current coverage percentage |
| **Sprint Burndown** | Iteration-specific progress |

### Widget Configuration Tips

- Use **Query Results** widgets with saved queries for dynamic content
- Set **Burndown** to the correct iteration and backlog level
- Add **Markdown** widgets for team announcements or links

---

## Analytics Service

The Analytics service is an OData-based reporting engine built into Azure DevOps.

### Key Analytics Views

| View | Data |
|------|------|
| **Work Items** | Current and historical state of all work items |
| **Boards** | Board-specific metrics (cycle time, lead time) |
| **Pipelines** | Build and release outcomes, durations, test results |
| **Test** | Test plan execution, pass rates, flaky tests |

### Access Analytics

- Built into dashboard widgets (Burndown, Velocity, CFD use Analytics automatically)
- **Analytics views** — create custom filtered views for Power BI consumption
- **OData queries** — direct API access for custom reporting

📖 [What is the Analytics service? — Microsoft Learn](https://learn.microsoft.com/azure/devops/report/powerbi/what-is-analytics?view=azure-devops)

---

## Power BI Integration

Connect Power BI to Azure DevOps Analytics for advanced reporting.

### Connection Methods

| Method | Best For |
|--------|----------|
| **Analytics views** | Pre-built filtered datasets; easiest setup |
| **OData queries** | Custom queries; most flexible |
| **Power BI Connector** | Direct connection from Power BI Desktop |

### Connect via OData

```
Power BI Desktop → Get Data → OData feed
URL: https://analytics.dev.azure.com/{org}/{project}/_odata/v4.0-preview/WorkItems?
  $filter=WorkItemType eq 'User Story'
  &$select=WorkItemId,Title,State,StoryPoints,ChangedDate
  &$expand=Iteration($select=IterationPath)
```

### Sample Reports

| Report | Metrics |
|--------|---------|
| Sprint Burndown | Remaining work, ideal trend, scope changes |
| Bug Trends | Open vs. closed, severity distribution, aging |
| Cycle Time | Average time from Active to Closed |
| Build Health | Pass rate, average duration, failure categories |
| Release Frequency | Deployments per week/month |

📖 [Connect to Power BI — Microsoft Learn](https://learn.microsoft.com/azure/devops/report/powerbi/connect-power-bi?view=azure-devops)

---

## Built-in Reports

Available without any setup under **Analytics** in the navigation:

| Report | Location |
|--------|----------|
| **Cumulative Flow Diagram** | Boards → Analytics |
| **Sprint Burndown** | Sprints → Analytics |
| **Velocity** | Sprints → Analytics |
| **Pipeline pass rate** | Pipelines → Analytics |
| **Test Results Trend** | Test Plans → Analytics |
| **Lead/Cycle Time** | Boards → Analytics |

---

## Best Practices

| Practice | Details |
|----------|---------|
| Create role-specific dashboards | Executive view, team view, DevOps view |
| Use Analytics views over queries for trends | Better performance and historical data |
| Limit widgets per dashboard | 10-15 maximum for readability |
| Auto-refresh dashboards | Set up on monitors for team visibility |
| Review dashboards in retrospectives | Ensure they drive action |
| Use permissions | Restrict dashboard editing to maintainers |

---

[← Back to Home](../README.md) | [Previous: Notifications & Collaboration](11-notifications-collaboration.md) | [Next: Automation & CLI →](13-automation-cli.md)
