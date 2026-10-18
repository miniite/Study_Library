---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/14_Access_data_in_a_shared_table_or_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Access data in a shared table or volume - Query a table's history data

[← Access data in a shared table or volume - Load a shared model for inference](<13_Access_data_in_a_shared_table_or_v.md>) · [Access data in a shared table or volume - Query a table using Apache Spark Structured Streaming →](<15_Access_data_in_a_shared_table_or_v.md>) · section 14/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If history is shared along with the table, you can query the table data as of a version or timestamp. Requires Databricks Runtime 12.2 LTS or above.

For example:

```sql
SELECT * FROM vaccine.vaccine_us.vaccine_us_distribution VERSION AS OF 3;
SELECT * FROM vaccine.vaccine_us.vaccine_us_distribution TIMESTAMP AS OF "2023-01-01 00:00:00";
```

In addition, if the change data feed (CDF) is enabled with the table, you can query the CDF. Both version and timestamp are supported:

```sql
SELECT * FROM table_changes('vaccine.vaccine_us.vaccine_us_distribution', 0, 3);
SELECT * FROM table_changes('vaccine.vaccine_us.vaccine_us_distribution', "2023-01-01 00:00:00", "2022-02-01 00:00:00");
```

For more information about change data feed, see [Use change data feed on Azure Databricks](<../../21_Tables/change_data_feed/_index.md>).
