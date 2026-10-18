---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/17_Read_tables_with_deletion_vectors"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Read tables with deletion vectors or column mapping enabled

[← Access data in a shared table or volume - Apply row filters and column masks](<16_Access_data_in_a_shared_table_or_v.md>) · [Read shared views →](<18_Read_shared_views.md>) · section 17/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deletion vectors are a storage optimization feature that your provider can enable on shared Delta tables. See [Deletion vectors in Databricks](<../../21_Tables/deletion_vectors.md>).

Azure Databricks also supports column mapping for Delta tables. See [Rename and drop columns with Delta Lake column mapping](<../../21_Tables/column_mapping.md>).

If your provider shared a table with deletion vectors or column mapping enabled, you can perform batch reads on the table using a SQL warehouse or a cluster running Databricks Runtime 14.1 or above. CDF and streaming queries require Databricks Runtime 14.2 or above.

You can perform batch queries as-is, because they can automatically resolve `responseFormat` based on the table features of the shared table.

To read a change data feed (CDF) or to perform streaming queries on shared tables with deletion vectors or column mapping enabled, set the additional option `responseFormat=delta`.

However, `responseFormat=delta` is optional in the following cases:

- You're on Databricks Runtime 16.4 or above and running a CDF query or a regular streaming query on shared tables with deletion vectors or column mapping enabled.
- You're on Databricks Runtime 17.3 or above and running a CDF streaming query.

The following examples show batch, CDF, and streaming queries:

```scala
import org.apache.spark.sql.SparkSession

// Batch query
spark.read.format("deltaSharing").table(<tableName>)

// CDF query
spark.read.format("deltaSharing")
  .option("readChangeFeed", "true")
  .option("responseFormat", "delta")
  .option("startingVersion", 1)
  .table(<tableName>)

// Streaming query
spark.readStream.format("deltaSharing").option("responseFormat", "delta").table(<tableName>)
```

## Read shared managed Iceberg tables

Reading shared managed Iceberg tables is the same as [reading shared tables](#access-data), with these exceptions:

**Support in Databricks-to-Open sharing:**

The instructions in this article focus on reading shared data using Azure Databricks user interfaces, specifically Unity Catalog syntax and interfaces. Due to the limitation on advanced Delta feature support for OpenSharing connectors, querying shared managed Iceberg tables using Python, Tableau, and Power BI is not supported.

**Change data feed:**

Change data feed is not supported for managed Iceberg tables.

**Azure Databricks Iceberg limitations:**

Iceberg table and managed Iceberg table limitations apply. See [Limitations](<../../21_Tables/iceberg/_index.md>).
