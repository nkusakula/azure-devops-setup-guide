# 8. GitHub Advanced Security for Azure DevOps

[← Back to Home](../README.md) | [Previous: Azure Test Plans](07-azure-test-plans.md) | [Next: Wiki & Documentation →](09-wiki-documentation.md)

---

## Overview

GitHub Advanced Security (GHAzDO) brings GitHub's security scanning capabilities — secret scanning, code scanning (CodeQL), and dependency scanning — directly into Azure DevOps.

📖 [GitHub Advanced Security for Azure DevOps — Microsoft Learn](https://learn.microsoft.com/azure/devops/repos/security/configure-github-advanced-security-features?view=azure-devops)

---

## Feature Summary

| Feature | What It Does |
|---------|--------------|
| **Secret Scanning** | Detects committed secrets (API keys, tokens, passwords) in repos |
| **Push Protection** | Blocks pushes containing detected secrets before they reach the repo |
| **Code Scanning (CodeQL)** | Static analysis to find vulnerabilities and code quality issues |
| **Dependency Scanning** | Identifies known vulnerabilities (CVEs) in open-source dependencies |

---

## Enable Advanced Security

### At Organization Level

1. **Organization Settings** → **Repositories** → **Settings**
2. Toggle **Enable GitHub Advanced Security for all new repositories**

### At Project/Repo Level

1. **Project Settings** → **Repositories** → Select repo
2. **Settings** tab → **Advanced Security** → **Enable**

> **Note:** Advanced Security is a paid feature billed per active committer ($49/month per committer as of 2025).

---

## Secret Scanning

Automatically scans all pushes for over 100+ secret patterns from providers including:

- Azure (subscription keys, SAS tokens, connection strings)
- AWS (access keys, secret keys)
- GitHub (PATs, OAuth tokens)
- Google Cloud (API keys, service account keys)
- Generic (private keys, JWTs, passwords in URLs)

### Push Protection

When enabled, pushes containing detected secrets are **blocked** at push time:

- Developer receives an error with the detected secret type and location
- Options: remove the secret, mark as false positive (with justification), or bypass (if permitted)

### Configure Push Protection

1. **Project Settings** → **Repositories** → Select repo
2. **Advanced Security** → **Push Protection** → **Enable**

📖 [Secret scanning — Microsoft Learn](https://learn.microsoft.com/azure/devops/repos/security/github-advanced-security-secret-scanning?view=azure-devops)

---

## Code Scanning (CodeQL)

CodeQL performs semantic code analysis to detect security vulnerabilities.

### Supported Languages

| Language | Status |
|----------|--------|
| C/C++ | GA |
| C# | GA |
| Go | GA |
| Java/Kotlin | GA |
| JavaScript/TypeScript | GA |
| Python | GA |
| Ruby | GA |
| Swift | Preview |

### Add to Pipeline

```yaml
# Add CodeQL scanning to your pipeline
- task: AdvancedSecurity-Codeql-Init@1
  inputs:
    languages: 'csharp'
    # querysuite: 'security-extended'  # optional: broader analysis

# Build your project (required for compiled languages)
- script: dotnet build
  displayName: 'Build'

- task: AdvancedSecurity-Codeql-Analyze@1
  displayName: 'CodeQL Analysis'

# Publish results to Advanced Security dashboard
- task: AdvancedSecurity-Publish@1
  displayName: 'Publish Results'
```

📖 [Code scanning — Microsoft Learn](https://learn.microsoft.com/azure/devops/repos/security/github-advanced-security-code-scanning?view=azure-devops)

---

## Dependency Scanning

Scans your project's manifest files for known vulnerabilities (CVEs).

### Supported Ecosystems

| Ecosystem | Manifest Files |
|-----------|---------------|
| npm | `package-lock.json` |
| NuGet | `packages.lock.json`, `.csproj` |
| Maven | `pom.xml` |
| Gradle | `gradle.lockfile` |
| pip | `requirements.txt` |
| Go | `go.sum` |
| Cargo | `Cargo.lock` |

### Add to Pipeline

```yaml
- task: AdvancedSecurity-Dependency-Scanning@1
  displayName: 'Dependency Scanning'

- task: AdvancedSecurity-Publish@1
  displayName: 'Publish Results'
```

📖 [Dependency scanning — Microsoft Learn](https://learn.microsoft.com/azure/devops/repos/security/github-advanced-security-dependency-scanning?view=azure-devops)

---

## Viewing & Managing Alerts

All security alerts appear in:

**Repos** → **Advanced Security** → **Alerts**

### Alert States

| State | Meaning |
|-------|---------|
| **Open** | Active vulnerability needing attention |
| **Closed – Fixed** | Vulnerability resolved in code |
| **Closed – Risk Accepted** | Acknowledged, won't fix (requires justification) |
| **Closed – False Positive** | Not actually a vulnerability |

### Alert Severity

| Severity | Action |
|----------|--------|
| **Critical** | Fix immediately — active exploitation possible |
| **High** | Fix in current sprint |
| **Medium** | Plan for upcoming sprint |
| **Low** | Track and address during maintenance |

---

## Best Practices

| Practice | Details |
|----------|---------|
| Enable push protection first | Prevents new secrets from entering repos |
| Rotate exposed secrets immediately | Don't just remove from code — revoke and regenerate |
| Run CodeQL on PR builds | Catch vulnerabilities before merge |
| Monitor dependency alerts weekly | Set up notifications for new CVEs |
| Use branch policies | Block merges if security alerts are open |

---

[← Back to Home](../README.md) | [Previous: Azure Test Plans](07-azure-test-plans.md) | [Next: Wiki & Documentation →](09-wiki-documentation.md)
