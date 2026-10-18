---
id: "TOOLS/Databricks/MS_Learn/21_Tables/convert_to_managed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert external or foreign Delta Lake tables to Unity Catalog managed tables

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed)

<!-- explainer:start -->
> **From Microsoft Learn** - Convert external or foreign Delta Lake tables to Unity Catalog managed tables with minimal downtime in Azure Databricks using `ALTER TABLE SET MANAGED`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed](https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog managed tables are the default and recommended table type in Azure Databricks. Unity Catalog manages storage, layout, and maintenance for you, which lowers storage and compute costs while keeping tables optimized automatically. For a full description of managed tables and their benefits, see [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<../managed/_index.md>).

To convert an external or foreign Delta Lake table to a Unity Catalog managed table in Azure Databricks, use the [`ALTER TABLE ... SET MANAGED`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table#set-managed) command or, for external tables, Catalog Explorer. The conversion retains table configurations, including name, settings, permissions, and views, and retains table history.

The exact `SET MANAGED` syntax depends on whether your source table is external or foreign. Using the wrong syntax for your source type causes the command to fail. Before you convert, see [Choose the correct command for your source table](#which-command).

For external table conversions, `SET MANAGED` also:

- Minimizes reader and writer downtime.
- Handles concurrent writes during conversion.
- Allows you to roll back a converted managed table to an external table.
- Redirects path-based reads and writes to allow legacy code to function after conversion.

Although you can also use `CREATE TABLE AS SELECT` (CTAS) to convert an external table to a managed table, Databricks recommends `SET MANAGED` for the preceding benefits.

## Sections (read in order)

1. [Choose the correct command for your source table](<01_Choose_the_correct_command_for_you.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Downtime and data copy times](<03_Downtime_and_data_copy_times.md>)
4. [Convert to a managed table](<04_Convert_to_a_managed_table.md>)
5. [Path-based redirect](<05_Path_based_redirect.md>)
6. [Troubleshooting conversion failures](<06_Troubleshooting_conversion_failure.md>)
7. [Roll back a managed table conversion](<07_Roll_back_a_managed_table_conversi.md>)
8. [Advanced topics](<08_Advanced_topics.md>)
9. [Limitations](<09_Limitations.md>)
