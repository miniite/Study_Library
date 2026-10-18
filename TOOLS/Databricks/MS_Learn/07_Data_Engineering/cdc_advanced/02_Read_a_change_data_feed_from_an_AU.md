---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc_advanced/02_Read_a_change_data_feed_from_an_AU"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced AUTO CDC topics - Read a change data feed from an AUTO CDC target table

[← Add, change, or delete data in a target streaming table](<01_Add_change_or_delete_data_in_a_tar.md>) · [Read a change data feed from a materialized view →](<03_Read_a_change_data_feed_from_a_mat.md>) · section 2/6 of [Advanced AUTO CDC topics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Advanced AUTO CDC topics in Lakeflow pipelines, including editing and reading CDC-produced data, and understanding advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Databricks Runtime 15.2 and above, you can read a change data feed from a streaming table that is the target of `AUTO CDC` or `AUTO CDC FROM SNAPSHOT` queries in the same way that you read a change data feed from other Delta tables. The following are required to read the change data feed from a target streaming table:

- The target streaming table must be published to Unity Catalog. See [Use Unity Catalog with pipelines](<../unity_catalog/_index.md>).
- To read the change data feed from the target streaming table, you must use Databricks Runtime 15.2 or above. To read the change data feed in a different pipeline, the pipeline must be configured to use Databricks Runtime 15.2 or above.

You read the change data feed from a target streaming table that was created in a Lakeflow pipeline the same way as reading a change data feed from other Delta tables. To learn more about using the Delta change data feed functionality, including examples in Python and SQL, see [Use change data feed on Azure Databricks](<../../21_Tables/change_data_feed/_index.md>).

Note

The change data feed record includes [metadata](<../../21_Tables/change_data_feed/_index.md>) identifying the type of change event. When a record is updated in a table, the metadata for the associated change records typically includes `_change_type` values set to `update_preimage` and `update_postimage` events.

However, the `_change_type` values are different if updates are made to the target streaming table that include changing primary key values. When changes include updates to primary keys, the `_change_type` metadata fields are set to `insert` and `delete` events. Changes to primary keys can occur when manual updates are made to one of the key fields with an `UPDATE` or `MERGE` statement or, for SCD type 2 tables, when the `__start_at` field changes to reflect an earlier start sequence value.

The `AUTO CDC` query determines the primary key values, which differ for SCD type 1 and SCD type 2 processing:

| SCD Type | Primary key |
| --- | --- |
| SCD type 1, and the pipelines Python interface | The primary key is the value of the `keys` parameter in the `create_auto_cdc_flow()` function. For the SQL interface the primary key is the columns defined by the `KEYS` clause in the `AUTO CDC ... INTO` statement. |
| SCD type 2 | The primary key is the `keys` parameter or `KEYS` clause plus the return value from the `coalesce(__START_AT, __END_AT)` operation, where `__START_AT` and `__END_AT` are the corresponding columns from the target streaming table. This uses `__START_AT` when available, and `__END_AT` when `__START_AT` is null (for example, the initial record). |
