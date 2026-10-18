---
id: "TOOLS/Databricks/MS_Learn/25_Administration/managed_disaster_recovery/06_Resources_created_by_managed_DR"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed disaster recovery - Resources created by managed DR

[← Set up replication](<05_Set_up_replication.md>) · [Deploy with Databricks Asset Bundles and Terraform →](<07_Deploy_with_Databricks_Asset_Bundl.md>) · section 6/11 of [Managed disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Use managed disaster recovery to replicate your Azure Databricks deployment across regions and fail over from the account console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a failover group, managed DR provisions auxiliary Unity Catalog resources that the replication pipeline uses to copy data between regions. In both the primary and secondary metastores, managed DR creates:

- A **connection** that points to the workspace in the other region.
- A **foreign catalog** for each replicated catalog. The foreign catalog references the corresponding catalog in the other region.

These resources appear alongside your own catalogs in Catalog Explorer. You can identify them by their comment, which notes that Azure Databricks disaster recovery created and manages them.

Important

By default, only a metastore admin can modify or delete these resources. Do not delete the connections or foreign catalogs that managed DR creates. Deleting either one breaks replication for the failover group.

### Stable workspace ID

Some tools identify a workspace by its workspace ID instead of its URL, including the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) and [Databricks Asset Bundles](<../../23_Developers/bundles_ac2b9f.md>). Each stable URL has a **stable workspace ID** that resolves to the current primary, so these tools keep targeting the active workspace after a failover. Use the stable workspace ID wherever a tool asks for a workspace ID, in the same way you would use a regular workspace ID.

To find the stable workspace ID, list the stable URLs for your account with the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) and read the `stable_workspace_id` field of the relevant stable URL:

```bash
databricks api get /api/disaster-recovery/v1/accounts/<account-id>/stable-urls
```
