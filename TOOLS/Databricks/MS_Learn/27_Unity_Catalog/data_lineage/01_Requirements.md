---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_lineage/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage in Unity Catalog - Requirements

[← overview](<_index.md>) · [View lineage in Catalog Explorer →](<02_View_lineage_in_Catalog_Explorer.md>) · section 1/5 of [Lineage in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use Unity Catalog data lineage to perform impact analysis, investigate root causes, and track sensitive data flow across Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To capture data lineage using Unity Catalog:

- Tables must be registered in a Unity Catalog metastore.
- External assets (those not registered in the Unity Catalog metastore) must be added as *external metadata* objects in Unity Catalog, configured to have relationships with other securable objects registered in your Unity Catalog metastore. See [External lineage](<../external_lineage/_index.md>).
- Queries must use the Spark DataFrame (for example, Spark SQL functions that return a DataFrame) or Databricks SQL interfaces such as notebooks or the SQL query editor.

To view data lineage:

- You must have at least the `BROWSE` privilege on the parent catalog of the table or view. The parent catalog must also be accessible from the workspace. See [Workspace-catalog binding](<../workspace_catalog_binding.md>).
- For notebooks, jobs, or dashboards, you must have permissions on these objects as defined by the access control settings in the workspace. For details, see [Permissions](#permissions).
- For a [Unity Catalog-enabled pipeline](<../../07_Data_Engineering/unity_catalog/_index.md>), you must have CAN VIEW permission on the pipeline.

Compute requirements:

- Lineage tracking of streaming between Delta tables requires Databricks Runtime 11.3 LTS or above.
- Column lineage tracking for Lakeflow pipeline workloads requires Databricks Runtime 13.3 LTS or above.

Networking requirements:

- You might need to update your outbound firewall rules to allow for connectivity to the Event Hubs endpoint in the Azure Databricks control plane. Typically this applies if your Azure Databricks workspace is deployed in your own VNet (also known as VNet injection). To get the Event Hubs endpoint for your workspace region, see [Metastore, artifact Blob storage, system tables storage, log Blob storage, and Event Hubs endpoint IP addresses](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#metastore-etc). For information about setting up user-defined routes (UDR) for Azure Databricks, see [User-defined route settings for Azure Databricks](<../../26_Security_compliance/udr.md>).
