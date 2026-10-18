---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/foreign_table_comments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/foreign-table-comments"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Comments on foreign tables

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/foreign-table-comments)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn which Lakehouse Federation data sources support syncing table and column comments for foreign tables in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/foreign-table-comments](https://learn.microsoft.com/en-us/azure/databricks/query-federation/foreign-table-comments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Lakehouse Federation can sync table and column comments from supported external data sources to foreign tables in Unity Catalog. Synced comments appear in table metadata, including Catalog Explorer, `DESCRIBE`, and `DESCRIBE EXTENDED` output.

## Requirements

- **Compute**: Use Databricks Runtime 18.2 or above, or a SQL warehouse on a channel that runs Databricks SQL version 2026.15 or above. See [SQL warehouse channels](https://learn.microsoft.com/en-us/azure/databricks/sql/release-notes/#channels).

## Supported data sources

Foreign table comments are synced for the following data sources:

- [Google BigQuery](<bigquery/_index.md>)
- [Hive metastore federation](<hms_federation_concepts/_index.md>)
- [MySQL](<mysql/_index.md>)
- [Oracle](<oracle/_index.md>) on Databricks Runtime 18 LTS or above

  Note

  Databricks Runtime 18 is newer than Databricks Runtime 18.0, 18.1, and 18.2. Features that would previously have shipped as a later numbered version now ship as dated updates to Databricks Runtime 18 instead. For details, see [About unified release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/18#unified-format).
- [PostgreSQL](<postgresql/_index.md>)
- [Amazon Redshift](<redshift/_index.md>)
- [Snowflake query federation](<snowflake.md>) and [Snowflake catalog federation](<snowflake_catalog_federation/_index.md>)
- [Teradata](<teradata/_index.md>)

- [OneLake catalog federation](<onelake/_index.md>) on Databricks Runtime 18 LTS or above

Foreign table comments are not synced for the following data sources:

- [Azure Synapse (SQL Data Warehouse)](<sqldw/_index.md>)
- [Databricks-to-Databricks query federation](<databricks/_index.md>)
- [Microsoft SQL Server](<sql_server/_index.md>)
- [Salesforce Data 360](<salesforce_data_cloud/_index.md>) and [Salesforce Data 360 file sharing](<salesforce_data_cloud_file_sharing.md>)

## Sync comments from the external source

For supported data sources, Azure Databricks fetches foreign table comments when it resolves foreign table metadata at query time. When comments change in the external source, the updated comments are synced the next time a query resolves the foreign table.

To sync comments without running a query against the table data, run `DESCRIBE EXTENDED` on the foreign table:

```sql
DESCRIBE EXTENDED <catalog-name>.<schema-name>.<table-name>;
```

## Turn off comment fetching

Set the `enableForeignCommentFetching` catalog option to `false` to skip the metadata-resolution overhead of comment fetching for MySQL, Oracle, PostgreSQL, Amazon Redshift, Snowflake, and Teradata sources. The option is `true` by default. Set it using the `OPTIONS` clause when you [create](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-catalog) or [alter](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-catalog) a catalog. Catalog Explorer doesn't expose this option.

When disabled, Azure Databricks preserves comments already stored in Unity Catalog but doesn't sync new or changed comments from the foreign source.
