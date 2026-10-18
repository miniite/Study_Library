---
id: "TOOLS/Databricks/MS_Learn/25_Administration/managed_disaster_recovery/10_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed disaster recovery - Limitations

[← Fail over and fail back](<09_Fail_over_and_fail_back.md>) · [Reference →](<11_Reference.md>) · section 10/11 of [Managed disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Use managed disaster recovery to replicate your Azure Databricks deployment across regions and fail over from the account console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managed DR has the following limitations:

- Not replicated: materialized views, streaming tables, Lakeflow pipelines, managed volumes, Unity Catalog and workspace secrets, ML models, model serving endpoints, vector search indexes, Delta shares, published AI/BI dashboards (drafts replicate), and Spark Structured Streaming outside Lakeflow pipelines. Tables with row filters or column masks, ABAC-tagged resources, and tables with Delta Lake archival support (`delta.timeUntilArchived`) are flagged as **Failed to replicate** in the system table, and these failures hold up RPO until you remove the resource from the failover group's scope. Metadata replication is not supported for non-Delta Lake external tables that use partition metadata.
- Managed table writes from external engines have limited detectability. Managed DR detects changes to Unity Catalog managed tables from writes made by Azure Databricks compute. Writes to a replicated managed table from an external (non-Azure Databricks) engine through open APIs, such as the Iceberg REST Catalog, might not be detected, so those writes might not replicate to the secondary and can be lost during failover. For tables you replicate with managed DR, write through Azure Databricks compute.
- Secondary in-scope catalogs are read-only. Read-only applies only to replicated entities. You can still set up your own replication for securables outside the managed DR scope. However, you cannot run compute on the secondary workspace while managed DR is enabled, which limits operating a do-it-yourself replication pipeline there.
- Renaming a Unity Catalog securable triggers a delete and recreate in the secondary. For managed tables, the rename re-replicates the table data on the next cycle. Avoid renaming during steady-state replication.
- `UNDROP` is not propagated to the secondary.
- Initial workspace asset bootstrap can take up to five days for large workspaces.

- Using [workspace storage firewall](<../../26_Security_compliance/firewall_support/_index.md>) on the workspace storage accounts used with managed DR requires manual configuration. You must allow the relevant control plane IP addresses at the storage firewall so Azure Databricks can replicate data. See [Requirements](#requirements).
