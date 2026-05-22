# 5. Azure Pipelines (CI/CD)

[← Back to Home](../README.md) | [Previous: Azure Repos](04-azure-repos.md) | [Next: Azure Artifacts →](06-azure-artifacts.md)

---

## Overview

Azure Pipelines provides cloud-hosted CI/CD that builds, tests, and deploys code from any Git repository to any target.

📖 [What is Azure Pipelines? — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/get-started/what-is-azure-pipelines?view=azure-devops)

---

## Pipeline Types

| Type | File | Use Case |
|------|------|----------|
| **YAML** | `azure-pipelines.yml` in repo | Recommended — pipeline-as-code, versioned |
| **Classic Build** | Web UI only | Legacy — no version control |
| **Classic Release** | Web UI only | Legacy — multi-stage YAML is preferred |

> **Recommendation:** Always use YAML pipelines. They support templates, approvals, environments, and are version-controlled alongside your code.

---

## Starter YAML Pipeline

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include:
      - main
  paths:
    exclude:
      - docs/**
      - '*.md'

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'

stages:
  - stage: Build
    displayName: 'Build & Test'
    jobs:
      - job: BuildJob
        steps:
          - task: UseDotNet@2
            inputs:
              packageType: 'sdk'
              version: '8.x'

          - script: dotnet build --configuration $(buildConfiguration)
            displayName: 'Build'

          - script: dotnet test --configuration $(buildConfiguration) --logger trx
            displayName: 'Test'

          - task: PublishTestResults@2
            inputs:
              testResultsFormat: 'VSTest'
              testResultsFiles: '**/*.trx'

          - task: PublishBuildArtifacts@1
            inputs:
              PathtoPublish: '$(Build.ArtifactStagingDirectory)'
              ArtifactName: 'drop'

  - stage: Deploy
    displayName: 'Deploy to Production'
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: DeployWeb
        environment: 'production'
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo "Deploying to production..."
                  displayName: 'Deploy'
```

📖 [YAML schema reference — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/yaml-schema/?view=azure-pipelines)

---

## Pipeline Templates

Templates promote reuse across pipelines.

### Template File (`templates/build-dotnet.yml`)

```yaml
parameters:
  - name: buildConfiguration
    type: string
    default: 'Release'
  - name: dotnetVersion
    type: string
    default: '8.x'

steps:
  - task: UseDotNet@2
    inputs:
      packageType: 'sdk'
      version: ${{ parameters.dotnetVersion }}

  - script: dotnet build --configuration ${{ parameters.buildConfiguration }}
    displayName: 'Build'

  - script: dotnet test --configuration ${{ parameters.buildConfiguration }}
    displayName: 'Test'
```

### Consuming the Template

```yaml
stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - template: templates/build-dotnet.yml
            parameters:
              buildConfiguration: 'Release'
              dotnetVersion: '8.x'
```

📖 [Template types & usage — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/process/templates?view=azure-devops)

---

## Environments & Approvals

Environments represent deployment targets and enable approval gates.

```yaml
# In your pipeline
- deployment: DeployProd
  environment: 'production'   # References the environment
  strategy:
    runOnce:
      deploy:
        steps:
          - script: echo "Deploying..."
```

### Configure Approvals

1. **Pipelines** → **Environments** → Select environment
2. Click **Approvals and checks**
3. Add:
   - **Approvals** — require sign-off from specific users/groups
   - **Branch control** — only deploy from specified branches
   - **Business hours** — restrict deployments to certain windows
   - **Exclusive lock** — prevent concurrent deployments
   - **Template check** — require pipelines extend an approved template

📖 [Define approvals and checks — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/process/approvals?view=azure-devops)

---

## Agent Pools

| Pool | Description |
|------|-------------|
| **Azure Pipelines (Microsoft-hosted)** | Fresh VM each run; zero maintenance |
| **Self-hosted** | Your own machines; needed for private networks, specialized software |
| **Scale-set agents** | Azure VMSS auto-scaling pool |

```bash
# List agent pools
az pipelines pool list --org https://dev.azure.com/MyOrg

# Create a self-hosted pool
az pipelines pool create --name "On-Prem-Pool" --org https://dev.azure.com/MyOrg
```

### Microsoft-Hosted Agent Images

| Image | `vmImage` Value |
|-------|-----------------|
| Ubuntu 22.04 | `ubuntu-latest` |
| Windows Server 2022 | `windows-latest` |
| macOS 14 (Sonoma) | `macos-latest` |

📖 [Microsoft-hosted agents — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/agents/hosted?view=azure-devops)

---

## Variables & Variable Groups

```yaml
# Inline variables
variables:
  myVar: 'hello'

# Variable groups (link to Azure Key Vault)
variables:
  - group: 'my-variable-group'
```

**Key Vault integration:**

1. Create a variable group linked to an Azure Key Vault
2. Authorize the service connection
3. Select the secrets to map as pipeline variables
4. Secrets are automatically masked in logs

📖 [Define variables — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/process/variables?view=azure-devops)

---

## Pipeline Security Best Practices

| Practice | Details |
|----------|---------|
| Use Workload Identity Federation | Avoid stored secrets for Azure connections |
| Limit pipeline permissions | Don't grant `Project Collection Build Service` admin rights |
| Use `checkout: none` when not needed | Reduce attack surface |
| Pin task versions | `UseDotNet@2` not `UseDotNet` |
| Protect secrets | Mark as secret; they're masked in logs |
| Use template required checks | Ensure all pipelines extend an approved template |
| Disable fork builds or require approval | Prevent secret exfiltration via PR |
| Enable retention policies | Auto-clean old runs (Organization Settings → Retention) |

📖 [Pipeline security best practices — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/security/overview?view=azure-devops)

---

## Parallel Jobs & Billing

| Tier | Microsoft-Hosted | Self-Hosted |
|------|-------------------|-------------|
| **Free** | 1 parallel job (60 min/month) | 1 parallel job (unlimited minutes) |
| **Paid** | $40/month per additional job | $15/month per additional job |

📖 [Configure and pay for parallel jobs — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/licensing/concurrent-jobs?view=azure-devops)

---

[← Back to Home](../README.md) | [Previous: Azure Repos](04-azure-repos.md) | [Next: Azure Artifacts →](06-azure-artifacts.md)
