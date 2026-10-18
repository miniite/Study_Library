---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_share/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage shares for OpenSharing - Requirements

[← overview](<_index.md>) · [View shares and share details →](<02_View_shares_and_share_details.md>) · section 1/5 of [Manage shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Manage OpenSharing shares in Azure Databricks. View shares and share details, review recipient permissions, update share contents, and delete shares.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Check that you meet the listed requirements for each task you want to complete.

| Task | Requirements |
| --- | --- |
| Grant recipient access to a share | - Be a metastore admin.   OR - Be a user with delegated permissions or ownership on both the share and the recipient objects, which means the user must fulfill both of the following requirements:   - Have both `USE SHARE` and `SET SHARE PERMISSION` privileges OR be the share owner   - Have `USE RECIPIENT` privilege OR be the recipient owner |
| View shares | - Be a metastore admin (can view all).   OR - Be a user with the `USE SHARE` privilege (can view all).   OR - Be the share object owner. |
| Update share owner | - Be a metastore admin. |
| Update share name | - Have the `CREATE SHARE` privilege. - Be the share owner. |
| Update other share properties | - Be the share owner. |
| Delete shares | - Be the share object owner. |
