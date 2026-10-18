---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/protected_branches"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/protected-branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Protected branches

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/protected-branches)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure branch protection rules to safeguard critical branches in Lakebase Postgres.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/protected-branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/protected-branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Protected branches help you safeguard critical branches from accidental modifications or deletions. Each project supports one protected branch.

## What are protected branches?

protected branches are branches with special rules that restrict certain operations. Lakebase's protected branches feature implements the following protections:

- Protected branches cannot be deleted
- Protected branches cannot be reset
- Projects with protected branches cannot be deleted
- Computes associated with a protected branch cannot be deleted
- New passwords are automatically generated for Postgres roles on branches created from protected branches. See [New passwords for child branches](#new-passwords-child-branches)
- Protected branches are not archived due to inactivity
- Data for protected branches is prioritized in Lakebase's storage cache, optimizing for query latency

## Query performance

Lakebase prioritizes data for protected branches in its storage cache, prioritizing performance of protected branches over other branches.

This makes protected branches the right choice for production workloads and latency-sensitive applications such as online feature serving that require fast, reliable response times.

## Set a branch as protected

To set a branch as protected:

1. Navigate to **Branches** in the Lakebase App and select the branch you want to protect.
2. Click **Protect** and confirm your selection.

Your branch is now designated as protected, as indicated by the shield icon that appears next to the branch name on the **Branches** page and branch details page.

## New passwords for child branches

When you create a branch in Lakebase, it includes all Postgres databases and roles from the parent branch. By default, Postgres roles on the child branch have the same passwords as on the parent branch. However, this does not apply to protected branches.

When you create a child branch from a protected branch, new passwords are automatically generated for the matching Postgres roles on the child branch.

This behavior is designed to prevent the exposure of passwords that could be used to access your protected branch. For example, if you have designated a production branch as protected, the automatic password change for child branches ensures that you can create child branches for development or testing without risking access to data on your production branch.

## Branch operations with protected branches

### Branch reset

When resetting a child branch from a protected parent, passwords for Postgres roles are handled as follows:

- Roles that already exist on the child branch retain their existing passwords
- Roles being copied from the protected parent get new passwords generated

This ensures existing connections to the child branch continue working for roles that already existed, while maintaining security for protected branches.

### Point-in-time restore

Point-in-time restore creates a new branch, so new passwords are automatically generated following the same protection rules as when creating any new branch from a protected source.

## Remove branch protection

To remove a protected branch designation:

1. Navigate to the branch page for the protected branch.
2. Click **More**, select **Set as unprotected**, and confirm your selection.
