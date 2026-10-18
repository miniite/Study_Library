---
id: "TOOLS/Databricks/MS_Learn/18_Compute/create/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a SQL warehouse - Requirements

[← overview](<_index.md>) · [Configure SQL warehouse settings →](<02_Configure_SQL_warehouse_settings.md>) · section 1/4 of [Create a SQL warehouse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about SQL warehouse requirements, how to configure and manage SQL warehouses using the Azure Databricks UI, and advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL warehouses have the following requirements:

- To create a SQL warehouse you must be a workspace admin or a user with unrestricted cluster creation permissions.
- Before you can create a serverless SQL warehouse in a [region that supports the feature](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support), there might be required steps. See [Set up serverless SQL warehouses](<../../25_Administration/serverless.md>).

- For classic or pro SQL warehouses, your Azure account must have adequate vCPU quota. The default vCPU quota is usually adequate to create a serverless SQL warehouse but might not be enough to scale the SQL warehouse or to create additional warehouses. See [Required Azure vCPU quota for classic and pro SQL warehouses](<../warehouse_behavior.md#required-azure-vcpu-quota>). You can [request additional vCPU quota](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/per-vm-quota-requests). Your Azure account may have limitations on how much vCPU quota you can request. Contact your Azure account team for more information.

## Create a SQL warehouse

To create a SQL warehouse using the web UI:

1. Click **SQL Warehouses** in the sidebar.
2. Click **Create SQL warehouse**.
3. Enter a **Name** for the warehouse.
4. (Optional) Configure warehouse settings. See [Configure SQL warehouse settings](#settings).
5. (Optional) Configure advanced options. See [Advanced options](#advanced).
6. Click **Create**.
7. (Optional) Configure access to the SQL warehouse. See [Manage a SQL warehouse](#manage).

Your created warehouse starts automatically.

![Default SQL warehouse config](<../../_media/sql_warehouse_config_bb351e_efa3ae.png>)
