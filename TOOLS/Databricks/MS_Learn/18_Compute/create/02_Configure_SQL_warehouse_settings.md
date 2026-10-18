---
id: "TOOLS/Databricks/MS_Learn/18_Compute/create/02_Configure_SQL_warehouse_settings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a SQL warehouse - Configure SQL warehouse settings

[← Requirements](<01_Requirements.md>) · [Set a user-level default warehouse →](<03_Set_a_user_level_default_warehouse.md>) · section 2/4 of [Create a SQL warehouse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about SQL warehouse requirements, how to configure and manage SQL warehouses using the Azure Databricks UI, and advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can modify the following settings while creating or editing a SQL warehouse:

- **Cluster Size** represents the size of the driver node and number of worker nodes associated with the cluster. The default is **X-Large**. To reduce query latency, increase the size.
- **Auto Stop** determines whether the warehouse stops if it's idle for the specified number of minutes. Idle SQL warehouses continue to accumulate DBU and cloud instance charges until they are stopped.

  - **Pro and classic SQL warehouses**: The default is 45 minutes, which is recommended for typical use. The minimum is 10 minutes.
  - **Serverless SQL warehouses**: The default is 10 minutes, which is recommended for typical use. The minimum is 5 minutes when you use the UI. Note that you can create a serverless SQL warehouse using the [SQL warehouses API](https://docs.databricks.com/api/workspace/warehouses), in which case you can set the Auto Stop value as low as 1 minute.
- **Scaling** sets the minimum and maximum number of clusters that will be used for a query. The default is a minimum and a maximum of one cluster. You can increase the maximum clusters if you want to handle more concurrent users for a given query. Azure Databricks recommends a cluster for every 10 concurrent queries.

  To maintain optimal performance, Azure Databricks recycles clusters that have been running for more than 24 hours. During recycling, Azure Databricks brings up a new cluster and begins transitioning new queries to it while decommissioning the old cluster. Existing queries continue to run on the old cluster until they finish.

  During this transition period, you may temporarily see a cluster count that exceeds the configured maximum. For example, if your maximum cluster count is set to 1, you might see 2 active clusters during recycling. Azure Databricks waits for all queries on the old cluster to finish before terminating it.

  Important

  If existing queries continue to run on the old cluster beyond 24 hours, Azure Databricks may eventually forcefully terminate the cluster to complete the recycling process. To reduce the risk of interruption, design long-running workloads to complete within 24 hours, or break them into smaller queries.
- **Type** determines the type of warehouse. If serverless is enabled in your account, serverless is the default. See [SQL warehouse types](<../warehouse_types.md>) for the list.

### Advanced options

Configure the following advanced options by expanding the **Advanced options** area when you create a new SQL warehouse or edit an existing SQL warehouse. You can also configure these options using the [SQL Warehouse API](https://docs.databricks.com/api/workspace/warehouses/create).

- **Tags**: Tags allow you to monitor the cost of cloud resources used by users and groups in your organization. You specify tags as key-value pairs.
- **Unity Catalog**: If Unity Catalog is enabled for the workspace, it is the default for all new warehouses in the workspace. If Unity Catalog is not enabled for your workspace, you do not see this option. See [What is Unity Catalog?](<../../27_Unity_Catalog/unity_catalog.md>).
- **Channel**: Use the Preview channel to test new functionality, including your queries and dashboards, before it becomes the Databricks SQL standard.

  The [release notes](https://learn.microsoft.com/en-us/azure/databricks/sql/release-notes/#channels) list what's in the latest preview version.

Important

Databricks recommends against using a preview version for production workloads. Because only workspace admins can view a warehouse's properties, including its channel, consider indicating that a Databricks SQL warehouse uses a preview version in that warehouse's name to prevent users from using it for production workloads.

Azure Databricks also supports per-warehouse statement timeouts that you can set with the SQL warehouses API. This option is API-only.

Important

Warehouse-level statement timeouts are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). A workspace admin must enable the **Warehouse Statement Timeout** preview from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

For details, see [Warehouse-level timeout](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/parameters/statement_timeout#warehouse-level-timeout).
