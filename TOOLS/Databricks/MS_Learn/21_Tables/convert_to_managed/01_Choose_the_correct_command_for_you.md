---
id: "TOOLS/Databricks/MS_Learn/21_Tables/convert_to_managed/01_Choose_the_correct_command_for_you"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert external or foreign Delta Lake tables to Unity Catalog managed tables - Choose the correct command for your source table

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/9 of [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Convert external or foreign Delta Lake tables to Unity Catalog managed tables with minimal downtime in Azure Databricks using `ALTER TABLE SET MANAGED`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed](https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

External tables and foreign tables use different `SET MANAGED` syntax. Confirm your source table type in Catalog Explorer or with `DESCRIBE EXTENDED` before you convert, then use the matching command, as described in the following table:

| Source table type | Command | Notes |
| --- | --- | --- |
| External | `ALTER TABLE ... SET MANAGED` | Don't add `MOVE` or `COPY`. See [the prerequisites](#prereqs-ext) and [conversion instructions](#convert-ext-sql). |
| Foreign | `ALTER TABLE ... SET MANAGED {MOVE \| COPY}` | You must specify either `MOVE` or `COPY`. See [the prerequisites](#prereqs-foreign) and [conversion instructions](#convert-foreign-sql). |

The `MOVE` and `COPY` options are for foreign tables only, because an external catalog manages a foreign table's data and metadata. `MOVE` and `COPY` control whether that source table stays accessible after conversion. External tables have no external catalog to preserve, so this choice doesn't apply to them.

If you use the incorrect command for your source table type, Spark raises the following errors:

- If you add `MOVE` or `COPY` options when converting an external table, the command fails with `DELTA_ALTER_TABLE_SET_MANAGED_UNSUPPORTED_COPY_MOVE_SYNTAX`. To resolve, run `ALTER TABLE ... SET MANAGED` without either option.
- If you omit both `MOVE` and `COPY` when converting a foreign table, the command fails with `DELTA_ALTER_TABLE_SET_MANAGED_COPY_OR_MOVE_REQUIRED`. To resolve, add either `MOVE` or `COPY`.
