---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/19_Read_shared_streaming_tables_and_m"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Read shared streaming tables and materialized views

[← Read shared views](<18_Read_shared_views.md>) · [Read shared metric views →](<20_Read_shared_metric_views.md>) · section 19/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reading shared streaming tables and materialized views is the same as [reading shared tables](#access-data), with these exceptions:

**Support in Databricks-to-Open sharing:**

The instructions on this page focus on reading shared data using Azure Databricks user interfaces, specifically Unity Catalog syntax and interfaces. You can also query shared streaming tables and materialized views using Apache Spark, Python, and BI tools like Tableau and Power BI. See [Read data shared with bearer tokens](<../read_data_open/_index.md>).

**Transactions:**

- You can run transactions on shared materialized views and streaming tables. See [transaction requirements and limitations](<../../21_Tables/transactions/09_Limitations.md#limitations>).

**SQL limitations**:

- The `current_recipient` function is not supported.
- The `DESCRIBE EXTENDED` command is not supported.

**Column mapping:**

If you are using classic compute when receiving a share from a different Azure Databricks account, you must specify the `responseFormat` like below when querying a materialized view or streaming tables with column mapping.

```python
spark.read.option("responseFormat", "delta").table("catalog_name.schema_name.mv_name")
```

If you are using classic compute when sharing within the same Azure Databricks account or serverless compute in any scenario, you can query without restrictions.

**Costs:**

For information on how sharing costs are computed, see [How do I incur and check OpenSharing costs?](<../opensharing/_index.md>).

### Materialized view specific exceptions

**History:**

You cannot query history.

**Refresh:**

You cannot access the refresh status and refresh schedule of the materialized view.

**View and streaming table creation:**

You cannot create streaming tables on shared materialized views.

### Streaming table specific exceptions

**History:**

Querying history is available under the following Databricks-to-Databricks sharing circumstances:

- You are using serverless compute when sharing with a different Azure Databricks account.
- You are using serverless or classic compute when sharing within the same Azure Databricks account.

For more information on different computes, see [Compute](<../../18_Compute/compute.md>).

**Refresh:**

You cannot access the refresh status and refresh schedule of the streaming table.
