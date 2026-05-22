# 16. Pricing & Licensing

[← Back to Home](../README.md) | [Previous: Best Practices & Governance](15-best-practices-governance.md)

---

## Overview

Azure DevOps Services uses a per-user access level model plus consumption-based charges for specific resources.

📖 [Azure DevOps pricing — Microsoft](https://azure.microsoft.com/pricing/details/devops/azure-devops-services/)

---

## Access Levels

| Level | Cost | Capabilities |
|-------|------|-------------|
| **Stakeholder** | Free (unlimited) | View boards, create/edit work items, view dashboards, view wiki, approve releases |
| **Basic** | Free for first 5 users; $6/user/month after | Full Repos, Pipelines, Boards, Artifacts access |
| **Basic + Test Plans** | $52/user/month | Everything in Basic + Test Plans (manual testing) |
| **Visual Studio Enterprise subscriber** | Included (no extra cost) | Basic + Test Plans included with VS Enterprise subscription |

> **Tip:** Stakeholder access is powerful — managers, PMs, and business stakeholders often don't need Basic.

---

## Free Tier Inclusions

| Resource | Free Allowance |
|----------|---------------|
| Users (Basic) | First 5 users |
| Users (Stakeholder) | Unlimited |
| Private repos | Unlimited |
| Artifacts storage | 2 GB per organization |
| Microsoft-hosted CI/CD (public projects) | 10 free parallel jobs; unlimited minutes |
| Microsoft-hosted CI/CD (private projects) | 1 free parallel job; 1,800 minutes/month |
| Self-hosted CI/CD | 1 free parallel job; unlimited minutes |

---

## Parallel Jobs

Parallel jobs determine how many pipeline jobs can run concurrently.

| Type | Free | Additional Cost |
|------|------|-----------------|
| **Microsoft-hosted (private)** | 1 job, 1,800 min/month | $40/job/month (unlimited minutes) |
| **Microsoft-hosted (public)** | 10 jobs, unlimited minutes | $40/job/month |
| **Self-hosted** | 1 job, unlimited minutes | $15/job/month |

### Estimating Parallel Job Needs

```
Parallel jobs needed ≈ (Number of pipeline runs per day × Average run duration in minutes) / Available minutes per day
```

**Rule of thumb:** Start with `(team size ÷ 4)` parallel jobs, then adjust based on queue wait times.

---

## Azure Artifacts Billing

| Tier | Storage | Cost |
|------|---------|------|
| Free | 2 GB | $0 |
| Additional | Per GB/month | $2/GB/month |

> Storage is measured across all feeds in the organization. Use retention policies to manage costs.

---

## Azure DevOps Server (On-Premises)

| License | Includes |
|---------|----------|
| **Azure DevOps Server** | Sold per user via Visual Studio subscriptions or CALs |
| **Visual Studio Professional** | Includes a CAL for Azure DevOps Server |
| **Visual Studio Enterprise** | Includes a CAL + Test Plans |

---

## Cost Optimization Tips

| Strategy | Impact |
|----------|--------|
| Use Stakeholder access for non-developers | Saves $6/user/month |
| Right-size parallel jobs | Don't overprovision — monitor queue times |
| Use self-hosted agents for heavy workloads | $15 vs. $40 for Microsoft-hosted |
| Implement artifact retention policies | Reduce storage costs |
| Leverage VS subscription benefits | Enterprise subscribers get Basic + Test Plans free |
| Consolidate organizations | Reduce duplicate Basic user costs |
| Use public projects for open source | 10 free parallel jobs, unlimited minutes |

---

## Billing Management

### View Current Usage

1. **Organization Settings** → **Billing**
2. Review user counts by access level
3. Check parallel job utilization
4. Monitor Artifacts storage

### Set Spending Limits

```bash
# Via Azure Portal → Azure DevOps organization billing
# Or set up Azure Cost Management alerts for the DevOps resource
```

### Link to Azure Subscription

1. **Organization Settings** → **Billing**
2. Click **Set up billing**
3. Select Azure subscription
4. Charges appear on your Azure invoice

---

## Feature Comparison by Access Level

| Feature | Stakeholder | Basic | Basic + Test Plans |
|---------|:-----------:|:-----:|:------------------:|
| Work items (create/edit) | ✅ | ✅ | ✅ |
| Boards (view) | ✅ | ✅ | ✅ |
| Boards (configure) | ❌ | ✅ | ✅ |
| Repos (full access) | ❌ | ✅ | ✅ |
| Pipelines (full access) | ❌ | ✅ | ✅ |
| Artifacts (full access) | ❌ | ✅ | ✅ |
| Test Plans | ❌ | ❌ | ✅ |
| Dashboards (view) | ✅ | ✅ | ✅ |
| Dashboards (create) | ❌ | ✅ | ✅ |
| Wiki (view) | ✅ | ✅ | ✅ |
| Wiki (edit) | ✅ | ✅ | ✅ |
| Approve releases | ✅ | ✅ | ✅ |

📖 [Access levels — Microsoft Learn](https://learn.microsoft.com/azure/devops/organizations/security/access-levels?view=azure-devops)

---

[← Back to Home](../README.md) | [Previous: Best Practices & Governance](15-best-practices-governance.md)
