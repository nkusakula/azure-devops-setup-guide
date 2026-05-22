# 2. Users, Security Groups & Permissions

[← Back to Home](../README.md) | [Previous: Organization & Project Setup](01-organization-project-setup.md) | [Next: Azure Boards →](03-azure-boards.md)

---

## Access Levels

Access levels control which web portal features a user can access.

| Access Level | Features | Included Free |
|---|---|---|
| **Stakeholder** | View boards, create/edit work items, view dashboards, approve releases | Unlimited |
| **Basic** | Full Boards, Repos, Pipelines, Test Plans (partial), Artifacts | First 5 users |
| **Basic + Test Plans** | Full manual testing, test authoring, feedback capture | Paid add-on |
| **Visual Studio Enterprise** | Same as Basic + Test Plans (included with VS subscription) | Via VS subscription |

> **Note:** Visual Studio subscribers get their access level at **no additional cost** when their subscription is linked.

📖 [Access levels — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/security/access-levels?view=azure-devops)

---

## Default Security Groups

### Organization Level

| Group | Purpose |
|-------|---------|
| **Project Collection Administrators** | Full control over all projects and settings |
| **Project Collection Build Administrators** | Manage build resources |
| **Project Collection Valid Users** | All authenticated users (auto-managed) |

### Project Level

| Group | Permissions |
|-------|-------------|
| **Project Administrators** | Full project control; manage teams, areas, iterations, settings |
| **Build Administrators** | Manage build pipelines |
| **Contributors** | Create and modify work items, code, pipelines |
| **Readers** | Read-only access to all project resources |

📖 [Default permissions and access — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/security/permissions-access?view=azure-devops)

---

## Microsoft Entra ID Integration (Recommended)

| Feature | Benefit |
|---------|---------|
| **Group sync** | Assign Entra ID groups to Azure DevOps groups for auto-membership |
| **Conditional Access** | Enforce MFA, compliant devices, location restrictions |
| **B2B Guest access** | Invite external partners with limited access |
| **Just-In-Time access** | Use PIM (Privileged Identity Management) for admin roles |

📖 [Connect to Microsoft Entra ID — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/accounts/connect-organization-to-azure-ad?view=azure-devops)

---

## Setting Permissions

### Via CLI

```bash
# List security namespaces
az devops security permission namespace list --org https://dev.azure.com/MyOrg

# Show permissions for a group
az devops security permission show \
  --namespace-id <namespace-id> \
  --subject <group-descriptor> \
  --token <permission-token>
```

### Via Web Portal

**Organization Settings** → **Permissions** → Select group → Manage members and permissions

### Permission Levels

| Level | Allow/Deny | Behavior |
|-------|-----------|----------|
| **Not set** | — | Falls back to parent (inherited) |
| **Allow** | ✓ | Grants the capability |
| **Deny** | ✗ | Blocks (overrides Allow at any level) |
| **Allow (inherited)** | ✓ | Inherited from parent group/resource |

> **Important:** Deny always wins. If a user is in two groups and one denies a permission, the deny takes effect.

📖 [Permission lookup guide — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/security/permissions-lookup-guide?view=azure-devops)

---

## Personal Access Tokens (PATs)

PATs authenticate to REST APIs and CLI. Best practices:

- **Scope narrowly** — grant only the permissions needed
- **Set short expiration** — 30–90 days maximum
- **Use workload identity federation** in pipelines instead of PATs
- **Audit regularly** — review token usage in audit logs
- **Never commit PATs to source control** — use GitHub Advanced Security secret scanning

```bash
# Create a PAT via CLI is not supported — use the web portal:
# User Settings → Personal Access Tokens → New Token
```

📖 [Use personal access tokens — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops)

---

## Audit Logging

Enable audit logging to track security-relevant events:

1. **Organization Settings** → **Auditing** → **Enable**
2. Configure audit streams to send events to:
   - Azure Monitor Logs (Log Analytics)
   - Splunk
   - Azure Event Grid

> Audit logs capture: permission changes, policy edits, extension installs, PAT creation, and more.

📖 [Access, export, and filter audit logs — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/audit/azure-devops-auditing?view=azure-devops)

---

## Security Hardening Quick Wins

| Action | How |
|--------|-----|
| Limit Project Collection Admins | Keep to 2–3 people maximum |
| Enforce Entra ID + Conditional Access | Require MFA for all users |
| Disable PAT creation for service accounts | Use managed identity + Workload Identity Federation |
| Enable IP allow-listing | Organization Settings → Policies |
| Review permissions quarterly | Use the Security REST API or built-in permission reports |
| Disable alternate authentication credentials | Legacy feature; should be off |

---

[← Back to Home](../README.md) | [Previous: Organization & Project Setup](01-organization-project-setup.md) | [Next: Azure Boards →](03-azure-boards.md)
