---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_lineage/02_View_lineage_in_Catalog_Explorer"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage in Unity Catalog - View lineage in Catalog Explorer

[← Requirements](<01_Requirements.md>) · [Get lineage using Genie Code →](<03_Get_lineage_using_Genie_Code.md>) · section 2/5 of [Lineage in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use Unity Catalog data lineage to perform impact analysis, investigate root causes, and track sensitive data flow across Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use Catalog Explorer to view table lineage:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Search or browse for your table.
3. Select the **Lineage** tab. The lineage panel appears and displays related tables.
4. To view an interactive graph of the data lineage, click **See Lineage Graph**.

   By default, one level is displayed in the graph. Click the ![Plus Sign Icon](<../../_media/plus_sign_icon_39b414_f000f0.png>) icon on a node to reveal more connections if they are available.
5. Click the icon on a connecting edge in the lineage graph to open the **Lineage details** panel.

   The **Lineage details** panel shows details about the connection, including source and target tables.

   ![Lineage graph.](<../../_media/uc_lineage_details_97c1ee_01bbc2.png>)
6. To view an asset associated with a table, select the asset in the **Lineage details** panel. You can filter by notebooks, jobs, pipelines, and queries.
7. To view column-level lineage, click a column in the graph to show links to related columns. For example, clicking on the `revenue` column in this sample graph shows the upstream columns from which the column was derived:

   ![Full menu column lineage.](<../../_media/uc_column_lineage_c0fc26_dbcc40.png>)

### View model service and provider lineage

To view lineage for a model service or external model provider (model provider service), open its **Lineage** tab in Catalog Explorer. For details, see [Track model service and provider lineage](<../../12_Unity_Gateway/ai_gateway_service_lineage.md>).

### View job lineage

To view job lineage, go to a table's **Lineage** tab, select **Jobs**, and select **Downstream**. The job name appears under **Job Name** as a consumer of the table.

### View dashboard lineage

To view dashboard lineage, go to a table's **Lineage** tab and click **Dashboards**. The dashboard appears under **Dashboard Name** as a consumer of the table.

### View UDF lineage

Use UDF lineage to track where a user-defined function (UDF) in Unity Catalog is used, so that you can assess the impact of modifying a shared UDF before you make any changes. UDF lineage tracks workloads that invoke a UDF, such as jobs, pipelines, notebooks, or SQL queries, along with data assets that reference the UDF in their definition. Unity Catalog captures UDF lineage for SQL, Python, and Scala UDFs.

To view lineage for a UDF:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Search or browse for the function.
3. Select the **Lineage** tab. The tab lists the assets connected to the UDF, along with each asset's **Direction**, **Type**, and **Last activity**.

The following example shows the **Lineage** tab for the `udf_demo.default.normalize_email` UDF. The downstream assets include the `customer_profiles_view` table, the queries and notebooks that call the function, and the job that runs it.

![The Lineage tab for a UDF in Catalog Explorer.](<../../_media/udf_lineage_tab_d1e5ab_b16104.png>)

UDFs used to transform data between tables or views are also captured in the lineage graph. In the following example, the **Lineage details** panel for the edge between the `customers` table and the `customer_profiles_view` view lists the `normalize_email` UDF that transforms the data:

![A UDF shown in the Lineage details panel of the lineage graph.](<../../_media/udf_lineage_graph_details_35c11e_e2ab8b.png>)

UDF lineage has the following limitations, in addition to the general [data lineage limitations](#limitations):

- Unity Catalog captures UDF lineage at the table level. Column-level UDF lineage is not captured.
- SQL UDFs are not captured from `INSERT`, `UPDATE`, and `MERGE` statements.
- Lineage is not captured for tables or functions referenced inside a UDF body.
- Table-valued functions, ML functions, and feature spec functions are not captured in lineage.
- You cannot query UDF lineage using the lineage system tables.
