# 6. Azure Artifacts (Package Management)

[← Back to Home](../README.md) | [Previous: Azure Pipelines](05-azure-pipelines.md) | [Next: Azure Test Plans →](07-azure-test-plans.md)

---

## Overview

Azure Artifacts hosts packages (NuGet, npm, Maven, Python, Cargo, Universal) in feeds you control, with upstream sources for caching public packages.

📖 [What is Azure Artifacts? — Microsoft Learn](https://learn.microsoft.com/azure/devops/artifacts/start-using-azure-artifacts?view=azure-devops)

---

## Create a Feed

```bash
# Create an organization-scoped feed
az artifacts feed create \
  --name "my-packages" \
  --org https://dev.azure.com/MyOrg \
  --scope organization

# Create a project-scoped feed
az artifacts feed create \
  --name "team-packages" \
  --org https://dev.azure.com/MyOrg \
  --project "MyProject" \
  --scope project
```

### Feed Visibility

| Scope | Accessible By |
|-------|---------------|
| **Organization** | All projects in the org |
| **Project** | Only users with access to that project |

---

## Supported Package Types

| Type | Ecosystem | Config File |
|------|-----------|-------------|
| **NuGet** | .NET | `nuget.config` |
| **npm** | Node.js | `.npmrc` |
| **Maven** | Java | `pom.xml` / `settings.xml` |
| **Gradle** | Java/Kotlin | `build.gradle` |
| **Python (PyPI)** | Python | `pip.ini` / `pip.conf` |
| **Cargo** | Rust | `.cargo/config.toml` |
| **Universal Packages** | Any binary | CLI-based |

---

## Upstream Sources

Upstream sources let your feed cache packages from public registries (npmjs.com, nuget.org, Maven Central, PyPI).

**Benefits:**
- Single feed URL for both internal and public packages
- Cached copies survive upstream outages
- Auditable — see exactly which versions your org uses
- Package saving — pin approved versions

```
Feed: my-packages
  ├── Upstream: nuget.org
  ├── Upstream: npmjs.com
  └── Upstream: pypi.org
```

📖 [Upstream sources — Microsoft Learn](https://learn.microsoft.com/azure/devops/artifacts/concepts/upstream-sources?view=azure-devops)

---

## Connect to a Feed

### NuGet (.NET)

```xml
<!-- nuget.config -->
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="MyFeed" value="https://pkgs.dev.azure.com/MyOrg/_packaging/my-packages/nuget/v3/index.json" />
  </packageSources>
</configuration>
```

### npm (Node.js)

```ini
# .npmrc (project-level)
registry=https://pkgs.dev.azure.com/MyOrg/_packaging/my-packages/npm/registry/
always-auth=true
```

### Python (pip)

```ini
# pip.conf
[global]
index-url=https://pkgs.dev.azure.com/MyOrg/_packaging/my-packages/pypi/simple/
```

📖 [Connect to feed — Microsoft Learn](https://learn.microsoft.com/azure/devops/artifacts/concepts/connect-to-feed?view=azure-devops)

---

## Publish Packages in Pipelines

### NuGet

```yaml
- task: NuGetCommand@2
  inputs:
    command: 'push'
    packagesToPush: '$(Build.ArtifactStagingDirectory)/**/*.nupkg'
    nuGetFeedType: 'internal'
    publishVstsFeed: 'my-packages'
```

### npm

```yaml
- task: Npm@1
  inputs:
    command: 'publish'
    publishRegistry: 'useFeed'
    publishFeed: 'MyProject/my-packages'
```

---

## Views (Promotion)

Views let you promote packages through quality stages:

| View | Purpose |
|------|---------|
| `@Local` | All packages in the feed (default) |
| `@Prerelease` | Packages promoted for testing |
| `@Release` | Production-quality packages |

```bash
# Promote a package to Release view
az artifacts universal publish ...  # then promote via REST API or UI
```

📖 [Feed views — Microsoft Learn](https://learn.microsoft.com/azure/devops/artifacts/concepts/views?view=azure-devops)

---

## Retention Policies

| Setting | Default | Recommendation |
|---------|---------|----------------|
| **Max versions per package** | 25 (org-scoped) | Adjust based on release cadence |
| **Days to keep recently downloaded** | 30 | Increase for compliance needs |

📖 [Artifacts storage and billing — Microsoft Learn](https://learn.microsoft.com/azure/devops/artifacts/artifact-storage?view=azure-devops)

---

## Storage & Billing

- **Free tier:** 2 GiB per organization
- **Paid:** $2 per additional GiB/month
- Storage is shared across all feeds in the organization
- Use `az artifacts feed list` to audit feed sizes

---

[← Back to Home](../README.md) | [Previous: Azure Pipelines](05-azure-pipelines.md) | [Next: Azure Test Plans →](07-azure-test-plans.md)
