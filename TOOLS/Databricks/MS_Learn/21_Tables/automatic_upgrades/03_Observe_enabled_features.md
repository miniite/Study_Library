---
id: "TOOLS/Databricks/MS_Learn/21_Tables/automatic_upgrades/03_Observe_enabled_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic upgrades - Observe enabled features

[← Supported features](<02_Supported_features.md>) · [Limitations →](<04_Limitations.md>) · section 3/5 of [Automatic upgrades](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Automatic upgrades enable recommended features on Unity Catalog managed Delta Lake and Apache Iceberg tables without code changes or manual `ALTER TABLE` statements, after verifying workload compatibility over an observation window.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades](https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To check if automatic upgrades turned on a feature on a table, look for a `SET TBLPROPERTIES` operation in the **History** tab in Catalog Explorer, or use `DESCRIBE HISTORY <table_name>`. If automatic upgrades performed the operation, the username field shows a hash value instead of a username, such as `4d137f29-62`. See [What is Catalog Explorer?](<../../06_Data_guides/catalog_explorer.md>) and [View table history](<../../06_Data_guides/database_objects_e3b4c9/05_View_table_contents_and_details.md#view-table-history>).

After automatic upgrades turn on features on tables in a new schema, view the schema defaults in the **Properties** tab in Catalog Explorer. For example, a schema with row tracking turned on shows a property such as `catalog.schema.enableRowTracking: "true"`. Existing schemas don't have automatic upgrades observability properties.

For account-wide visibility, query the automatic upgrades system table. This table records each feature that automatic upgrades add to a table, when it was added, and which table was affected, so you can audit upgrade activity across all of your workspaces. See [Automatic upgrades system table reference](<../../25_Administration/automatic_upgrades.md>).

## Manage recommended features

Administrators can revert changes from an upgrade or turn off features on individual tables.

### Revert changes

Use `RESTORE` to revert the data and metadata for a table to a version before the feature was turned on:

```sql
RESTORE TABLE <table_name> TO VERSION AS OF <version>;
RESTORE TABLE <table_name> TO TIMESTAMP AS OF <timestamp>;
```

See [Restore a table to an earlier state](<../history/_index.md>) for more information about table history and restore.

### Turn off features for tables

To turn off a feature on an individual table:

```sql
ALTER TABLE <table_name> DROP FEATURE <feature_name>
```

Automatic upgrades don't turn on a feature again after you manually turn it off.
