# 4. Azure Repos (Source Control)

[← Back to Home](../README.md) | [Previous: Azure Boards](03-azure-boards.md) | [Next: Azure Pipelines →](05-azure-pipelines.md)

---

## Overview

Azure Repos provides Git repositories (or TFVC, legacy) hosted in Azure DevOps with branch policies, pull requests, and code search.

📖 [What is Azure Repos? — Microsoft Learn](https://learn.microsoft.com/azure/devops/repos/get-started/what-is-repos?view=azure-devops)

---

## Create & Clone a Repository

```bash
# Create a new repo
az repos create --name "my-service" --org https://dev.azure.com/MyOrg --project "MyProject"

# Clone via HTTPS
git clone https://dev.azure.com/MyOrg/MyProject/_git/my-service

# Clone via SSH (requires SSH key configured)
git clone git@ssh.dev.azure.com:v3/MyOrg/MyProject/my-service
```

### Authentication Options

| Method | Use Case |
|--------|----------|
| **Git Credential Manager** | Interactive dev machines (recommended) |
| **SSH keys** | Headless machines, scripted operations |
| **PAT** | Service accounts, legacy integrations |
| **Managed Identity** | Azure-hosted agents (via AzurePipelinesCredential) |

📖 [Authentication overview — Microsoft Learn](https://learn.microsoft.com/azure/devops/repos/git/auth-overview?view=azure-devops)

---

## Branching Strategies

### Git Flow

```
main ─────────────────────────────────► (production)
  └── develop ─────────────────────────► (integration)
       ├── feature/login ──► merge back
       ├── feature/api ────► merge back
       └── release/1.0 ───► merge to main + develop
```

### Trunk-Based Development (Recommended for CI/CD)

```
main ─────────────────────────────────► (production, always deployable)
  ├── feature/short-lived-1 ──► merge (< 2 days)
  ├── feature/short-lived-2 ──► merge (< 2 days)
  └── release/1.0 (optional) ──► cherry-pick fixes
```

### Release Flow (Microsoft's internal model)

```
main ─────────────────────────────────► (development)
  └── release/2025-Q1 ──► deployed, hot-fixes cherry-picked
```

📖 [Adopt a Git branching strategy — Microsoft Learn](https://learn.microsoft.com/azure/devops/repos/git/git-branching-guidance?view=azure-devops)

---

## Branch Policies

Protect your branches by requiring specific criteria before merging.

```bash
# Require minimum 2 reviewers on main
az repos policy approver-count create \
  --branch main \
  --repository-id <repo-id> \
  --minimum-approver-count 2 \
  --creator-vote-counts false \
  --reset-on-source-push true \
  --blocking true \
  --enabled true

# Require linked work items
az repos policy work-item-linking create \
  --branch main \
  --repository-id <repo-id> \
  --blocking true \
  --enabled true

# Require successful build
az repos policy build create \
  --branch main \
  --repository-id <repo-id> \
  --build-definition-id <pipeline-id> \
  --queue-on-source-update-only true \
  --valid-duration 720 \
  --blocking true \
  --enabled true
```

### Available Branch Policies

| Policy | Purpose |
|--------|---------|
| **Minimum reviewers** | Require N approvals before merge |
| **Build validation** | Must pass a specified pipeline |
| **Work item linking** | Must reference a work item |
| **Comment resolution** | All PR comments must be resolved |
| **Merge strategy** | Enforce squash, rebase, or no fast-forward |
| **Status checks** | Third-party/custom status must succeed |
| **Automatically included reviewers** | Auto-assign reviewers for paths/files |
| **Reset votes on push** | Clear approvals when new commits are pushed |

📖 [Branch policies — Microsoft Learn](https://learn.microsoft.com/azure/devops/repos/git/branch-policies?view=azure-devops)

---

## Pull Request Best Practices

| Practice | Why |
|----------|-----|
| Keep PRs small (< 400 lines) | Easier to review, fewer bugs |
| Use draft PRs | Signal work-in-progress; no notifications |
| Add PR templates | Ensure consistent description format |
| Require linked work items | Maintain traceability |
| Use auto-complete | Merge automatically once policies pass |
| Set up optional reviewers by path | `/src/api/**` → API team |

### PR Templates

Create a file at the root of your repo:

```markdown
<!-- .azuredevops/pull_request_template.md -->
## Summary
<!-- What does this PR do? -->

## Related Work Items
<!-- AB#1234 -->

## Testing Done
<!-- How was this tested? -->

## Checklist
- [ ] Unit tests added/updated
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
```

📖 [Improve PR descriptions with templates — Microsoft Learn](https://learn.microsoft.com/azure/devops/repos/git/pull-request-templates?view=azure-devops)

---

## .gitignore & Repository Configuration

```bash
# Initialize with common .gitignore
az repos import create --git-url https://github.com/github/gitignore.git ...

# Or create manually
# Refer to https://github.com/github/gitignore for language-specific templates
```

### Recommended Repo Settings

| Setting | Recommendation |
|---------|----------------|
| Default branch | `main` (rename if legacy `master`) |
| Forks | Enable for inner-source collaboration |
| Repository size | Keep under 10 GB (use Git LFS for large files) |
| Commit author validation | Enable to enforce identity |
| Case enforcement | Enable (avoids cross-platform issues) |

---

## Code Search

Azure DevOps includes a **Code Search** extension for full-text search across repos:

- Search by file name, path, content, or extension
- Filter by project, repo, branch
- Use operators: `NOT`, `OR`, `path:`, `ext:`, `repo:`, `proj:`

📖 [Search your code — Microsoft Learn](https://learn.microsoft.com/azure/devops/project/search/functional-code-search?view=azure-devops)

---

[← Back to Home](../README.md) | [Previous: Azure Boards](03-azure-boards.md) | [Next: Azure Pipelines →](05-azure-pipelines.md)
