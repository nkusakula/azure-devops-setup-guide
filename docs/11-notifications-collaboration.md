# 11. Notifications & Collaboration

[← Back to Home](../README.md) | [Previous: Service Connections](10-service-connections.md) | [Next: Dashboards & Analytics →](12-dashboards-analytics.md)

---

## Overview

Azure DevOps integrates with email, Microsoft Teams, Slack, and external services via notifications, apps, and service hooks.

📖 [About notifications — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/notifications/about-notifications?view=azure-devops)

---

## Notification Subscriptions

### Subscription Levels

| Level | Scope | Managed By |
|-------|-------|------------|
| **Personal** | Individual user | The user |
| **Team** | All members of a team | Team admins |
| **Organization/Project** | All users in org/project | Project Collection Admins |

### Common Notification Triggers

| Category | Example Events |
|----------|---------------|
| **Work Items** | Assigned to me, state changed, commented |
| **Pull Requests** | Created, reviewer added, vote cast, merged |
| **Builds** | Failed, succeeded, partially succeeded |
| **Releases** | Deployment completed, approval pending |
| **Code** | Push to branch, PR comment on my code |

### Create a Team Notification

1. **Project Settings** → **Notifications** (or Team → **Notifications**)
2. Click **New subscription**
3. Select category (e.g., "Build completed")
4. Configure filters (e.g., "only my builds" or "specific pipeline")
5. Choose delivery: email or preferred channel

---

## Microsoft Teams Integration

### Azure Boards App for Teams

```
1. In Teams, go to Apps → search "Azure Boards"
2. Add to your team channel
3. Run: @Azure Boards signin
4. Link a project: @Azure Boards link [project URL]
5. Subscribe: @Azure Boards subscribe [URL or area path]
```

### Azure Pipelines App for Teams

```
1. In Teams, go to Apps → search "Azure Pipelines"
2. Add to your team channel
3. Run: @Azure Pipelines signin
4. Subscribe: @Azure Pipelines subscribe [pipeline URL]
```

### Azure Repos App for Teams

```
1. In Teams, go to Apps → search "Azure Repos"
2. Add to your team channel
3. Subscribe: @Azure Repos subscribe [repo URL]
```

📖 [Azure DevOps with Microsoft Teams — Microsoft Learn](https://learn.microsoft.com/azure/devops/boards/integrations/boards-teams?view=azure-devops)

---

## Slack Integration

### Azure Boards App for Slack

```
1. In Slack, go to Apps → search "Azure Boards"
2. Install and authorize
3. Run: /azboards signin
4. Link: /azboards link [project URL]
5. Subscribe: /azboards subscribe [area path or URL]
```

### Azure Pipelines App for Slack

```
1. In Slack, go to Apps → search "Azure Pipelines"
2. Run: /azpipelines signin
3. Subscribe: /azpipelines subscribe [pipeline URL]
```

### Azure Repos App for Slack

```
1. In Slack, go to Apps → search "Azure Repos"
2. Run: /azrepos signin
3. Subscribe: /azrepos subscribe [repo URL]
```

📖 [Azure DevOps with Slack — Microsoft Learn](https://learn.microsoft.com/azure/devops/boards/integrations/boards-slack?view=azure-devops)

---

## Service Hooks

Service hooks let Azure DevOps push real-time event notifications to external services.

### Supported Services

| Service | Use Case |
|---------|----------|
| **Webhooks** | Custom HTTP endpoints |
| **Slack** | Channel notifications |
| **Microsoft Teams** | Channel notifications |
| **Trello** | Create cards from events |
| **Jenkins** | Trigger builds |
| **Datadog** | Send events to monitoring |
| **Grafana** | Annotations on dashboards |
| **Azure Service Bus** | Queue messages for processing |
| **Azure Storage** | Log events to queues/blobs |
| **Zapier** | No-code automation triggers |

### Create a Webhook Service Hook

1. **Project Settings** → **Service hooks**
2. Click **Create subscription**
3. Select **Web Hooks**
4. Choose trigger (e.g., "Work item created")
5. Configure filters (area path, work item type)
6. Enter your endpoint URL
7. Test and save

### Webhook Payload Example

```json
{
  "eventType": "workitem.created",
  "resource": {
    "id": 123,
    "fields": {
      "System.Title": "Fix login bug",
      "System.State": "New",
      "System.AssignedTo": "user@example.com"
    }
  },
  "resourceVersion": "1.0"
}
```

📖 [Service hooks — Microsoft Learn](https://learn.microsoft.com/azure/devops/service-hooks/overview?view=azure-devops)

---

## Email Notifications

### Configure Personal Email Preferences

1. **User Settings (gear icon)** → **Notifications**
2. Set delivery preference:
   - **Preferred email address** — where notifications are sent
   - **Delivery** — Immediately, daily digest, or no delivery
3. Create custom subscriptions or opt out of defaults

### Reducing Notification Noise

| Strategy | How |
|----------|-----|
| Use team subscriptions | Centralize instead of duplicating per-person |
| Filter by area path | Only get notified for your team's work |
| Disable defaults you don't need | Unsubscribe from auto-created subscriptions |
| Use "My activity only" filters | Only notify on items you own or follow |

---

[← Back to Home](../README.md) | [Previous: Service Connections](10-service-connections.md) | [Next: Dashboards & Analytics →](12-dashboards-analytics.md)
