---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/streaming/05_Monitor_runs_using_query_history"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone streaming tables - Monitor runs using query history

[← Permanently delete records from a streaming table](<04_Permanently_delete_records_from_a.md>) · [overview ↑](<_index.md>) · section 5/5 of [Use standalone streaming tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Create, refresh, and monitor standalone streaming tables with `CREATE OR REFRESH STREAMING TABLE`, including Auto Loader ingestion and AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the query history page to access query details and query profiles that can help you identify poorly performing queries and bottlenecks in the pipeline used to run your streaming table updates. For an overview of the kind of information available in query histories and query profiles, see [Query history](<../query_history.md>) and [Query profile](<../query_profile/_index.md>).

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Workspace admins can control access to this feature from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

All statements related to streaming tables appear in the query history. You can use the **Statement** drop-down filter to select any command and inspect the related queries. All `CREATE` statements are followed by a `REFRESH` statement that executes asynchronously on a pipeline. The `REFRESH` statements typically include detailed query plans that provide insights into optimizing performance.

To access `REFRESH` statements in the query history UI, use the following steps:

1. Click ![History icon.](<../../_media/historyicon_ea60e6_a426eb.svg>) in the left sidebar to open the **Query History** UI.
2. Select the **REFRESH** checkbox from the **Statement** drop-down filter.
3. Click the name of the query statement to view summary details like the duration of the query and aggregated metrics.
4. Click **See query profile** to open the query profile. See [Query profile](<../query_profile/_index.md>) for details about navigating the query profile.
5. Optionally, you can use the links in the **Query Source** section to open the related query or pipeline.

You can also access query details using links in the SQL editor or from a notebook attached to a SQL warehouse.

## Access streaming tables from external clients

To access streaming tables from external Delta Lake or Iceberg clients that don't support open APIs, you can use [Compatibility Mode](<../../06_Data_guides/compatibility_mode/_index.md>). Compatibility Mode creates a read-only version of your streaming table that can be accessed by any Delta Lake or Iceberg client.

## Additional resources

- [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>)
- [`read_files` table-valued function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_files)
- [`read_kafka` table-valued function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_kafka)
- [CREATE STREAMING TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-streaming-table)
- [ALTER STREAMING TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-streaming-table)
- [Use standalone materialized views](<../materialized/_index.md>)
- [The AUTO CDC APIs: Simplify change data capture with pipelines](<../../07_Data_Engineering/cdc/_index.md>)
