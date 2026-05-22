# 7. Azure Test Plans

[← Back to Home](../README.md) | [Previous: Azure Artifacts](06-azure-artifacts.md) | [Next: Advanced Security →](08-advanced-security.md)

---

## Overview

Azure Test Plans provides manual and exploratory testing tools with traceability to work items and pipelines.

📖 [What is Azure Test Plans? — Microsoft Learn](https://learn.microsoft.com/azure/devops/test/overview?view=azure-devops)

---

## Access Requirements

| Feature | Required Access Level |
|---------|----------------------|
| Execute manual tests | **Basic + Test Plans** or VS Enterprise |
| Create test plans/suites | Basic + Test Plans |
| Exploratory testing (browser extension) | Basic + Test Plans |
| View test results | Basic (or Stakeholder for read-only) |

---

## Test Plan Structure

```
Test Plan (e.g., "Release 2.0 Testing")
  └── Test Suite (static, requirement-based, or query-based)
       └── Test Case (work item with steps)
            └── Test Step (action + expected result)
```

### Create Test Plans via CLI

```bash
# Note: Test Plans are primarily managed via the web portal or REST API
# Work items of type "Test Case" can be created via CLI:
az boards work-item create \
  --type "Test Case" \
  --title "Verify login with valid credentials" \
  --project "MyProject"
```

---

## Test Suite Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Static** | Manually add test cases | Organized by module/area |
| **Requirement-based** | Auto-populates from linked User Story/PBI | Traceability to requirements |
| **Query-based** | Dynamically includes test cases matching a query | Cross-cutting scenarios |

---

## Writing Good Test Cases

```markdown
**Test Case:** Verify user login with valid credentials

**Preconditions:** User account exists with known password

| # | Action | Expected Result |
|---|--------|-----------------|
| 1 | Navigate to /login | Login page displayed |
| 2 | Enter valid email | Email accepted |
| 3 | Enter valid password | Password field populated |
| 4 | Click "Sign In" | Redirected to dashboard |
| 5 | Verify user name displayed | Shows "Welcome, {name}" |
```

### Shared Steps

For common sequences (e.g., "Log in as admin"), create **Shared Steps** work items and reference them across test cases.

---

## Test Configurations

Run the same test cases across different environments:

| Configuration Variable | Example Values |
|------------------------|----------------|
| Browser | Chrome, Firefox, Edge, Safari |
| Operating System | Windows 11, macOS, Ubuntu |
| Device | Desktop, Tablet, Mobile |
| Environment | Staging, Production |

📖 [Test different configurations — Microsoft Learn](https://learn.microsoft.com/azure/devops/test/test-different-configurations?view=azure-devops)

---

## Exploratory Testing

Use the **Test & Feedback** browser extension for ad-hoc testing:

1. Install from [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ms.vss-exploratorytesting-web)
2. Connect to your Azure DevOps organization
3. Start a session — captures screenshots, notes, screen recordings
4. File bugs directly with attached evidence

📖 [Exploratory testing — Microsoft Learn](https://learn.microsoft.com/azure/devops/test/explore-workitems-exploratory-testing?view=azure-devops)

---

## Pipeline Test Integration

```yaml
# Publish test results from pipelines
- task: PublishTestResults@2
  inputs:
    testResultsFormat: 'VSTest'  # or JUnit, NUnit, xUnit
    testResultsFiles: '**/*.trx'
    mergeTestResults: true
    testRunTitle: 'Unit Tests'

# Publish code coverage
- task: PublishCodeCoverageResults@2
  inputs:
    summaryFileLocation: '$(System.DefaultWorkingDirectory)/**/coverage.cobertura.xml'
```

---

## Test Analytics

View pass/fail trends, flaky tests, and test duration analytics:

- **Test Plans** → **Progress Report** — overall plan completion
- **Pipelines** → **Test Runs** — automated test results
- **Analytics** → Test failure trends, flaky test detection

📖 [Test Analytics — Microsoft Learn](https://learn.microsoft.com/azure/devops/pipelines/test/test-analytics?view=azure-devops)

---

[← Back to Home](../README.md) | [Previous: Azure Artifacts](06-azure-artifacts.md) | [Next: Advanced Security →](08-advanced-security.md)
