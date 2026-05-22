# 10. Service Connections

[← Back to Home](../README.md) | [Previous: Wiki & Documentation](09-wiki-documentation.md) | [Next: Notifications & Collaboration →](11-notifications-collaboration.md)

---

## Overview

Service connections authenticate Azure Pipelines to external services (Azure, AWS, Docker Hub, Kubernetes, etc.) without embedding secrets in pipeline code.

📖 [Manage service connections — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/library/service-endpoints?view=azure-devops)

---

## Recommended: Workload Identity Federation (OIDC)

Workload Identity Federation is the **recommended approach** — it uses federated credentials (OIDC) instead of stored secrets, eliminating secret rotation concerns.

### How It Works

```
Azure Pipeline → Issues OIDC token → Entra ID validates → Grants Azure access
```

- No secrets stored in Azure DevOps
- No expiration/rotation to manage
- Based on trust relationship between Azure DevOps and Entra ID

### Create via CLI

```bash
# Create an Azure Resource Manager service connection with Workload Identity Federation
az devops service-endpoint create \
  --service-endpoint-configuration ./service-connection.json \
  --org https://dev.azure.com/MyOrg \
  --project "MyProject"
```

### Create via Portal

1. **Project Settings** → **Service connections** → **New service connection**
2. Select **Azure Resource Manager**
3. Choose **Workload Identity federation (automatic)** — recommended
4. Select subscription and resource group
5. Name the connection and save

📖 [Workload Identity Federation — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/library/connect-to-azure?view=azure-devops#create-an-azure-resource-manager-service-connection-that-uses-workload-identity-federation)

---

## Service Connection Types

| Type | Use Case |
|------|----------|
| **Azure Resource Manager** | Deploy to Azure subscriptions |
| **Docker Registry** | Push/pull container images |
| **Kubernetes** | Deploy to K8s clusters |
| **GitHub** | Access GitHub repos |
| **SSH** | Connect to remote machines |
| **Generic** | Custom endpoints (REST APIs) |
| **npm** | Connect to npm registries |
| **NuGet** | Connect to NuGet feeds |
| **Azure Repos/Team Foundation Server** | Cross-org repo access |

---

## Authentication Methods Comparison

| Method | Secret Storage | Rotation | Recommendation |
|--------|---------------|----------|----------------|
| **Workload Identity Federation** | None (OIDC) | Not needed | ✅ **Recommended** |
| **Managed Identity** | None (MSI) | Not needed | ✅ For self-hosted agents on Azure |
| **Service Principal (secret)** | Client secret | Every 1-2 years | ⚠️ Legacy — migrate to federation |
| **Service Principal (certificate)** | Certificate | On expiry | ⚠️ Acceptable where federation isn't possible |

---

## Using AzurePipelinesCredential in Code

For applications that need to authenticate to Azure services during pipeline execution:

```csharp
// .NET — uses the pipeline's service connection identity
using Azure.Identity;

var credential = new AzurePipelinesCredential(
    tenantId: "$(AZURE_TENANT_ID)",
    clientId: "$(AZURE_CLIENT_ID)",
    serviceConnectionId: "$(AZURE_SERVICE_CONNECTION_ID)",
    systemAccessToken: "$(System.AccessToken)"
);

var client = new SecretClient(new Uri("https://myvault.vault.azure.net/"), credential);
```

📖 [AzurePipelinesCredential — Microsoft Learn](https://learn.microsoft.com/dotnet/api/azure.identity.azurepipelinescredential)

---

## Security Best Practices

| Practice | Details |
|----------|---------|
| Use Workload Identity Federation | Eliminates secret sprawl |
| Scope to resource groups | Don't grant subscription-wide access unless needed |
| Require pipeline approval | Set "Require approval" on production connections |
| Limit to specific pipelines | Under security settings, restrict which pipelines can use the connection |
| Audit regularly | Review **Project Settings** → **Service connections** quarterly |
| Use descriptive names | e.g., `azure-prod-rg-webapp` not `SC1` |

### Restrict Pipeline Access

1. **Service connection** → **Security**
2. Disable **"Grant access permission to all pipelines"**
3. Individually authorize only the pipelines that need it

---

## Manage via CLI

```bash
# List all service connections in a project
az devops service-endpoint list \
  --org https://dev.azure.com/MyOrg \
  --project "MyProject" \
  --output table

# Delete a service connection
az devops service-endpoint delete \
  --id <service-connection-id> \
  --org https://dev.azure.com/MyOrg \
  --project "MyProject"
```

---

## Converting Existing Connections to Workload Identity Federation

1. **Project Settings** → **Service connections**
2. Select the service connection to convert
3. Click **Convert** (available for ARM connections with secrets)
4. Follow the prompts to set up federated credentials
5. Test the connection after conversion

📖 [Convert to Workload Identity — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/library/connect-to-azure?view=azure-devops#convert-an-existing-arm-service-connection-to-use-workload-identity-federation)

---

[← Back to Home](../README.md) | [Previous: Wiki & Documentation](09-wiki-documentation.md) | [Next: Notifications & Collaboration →](11-notifications-collaboration.md)
