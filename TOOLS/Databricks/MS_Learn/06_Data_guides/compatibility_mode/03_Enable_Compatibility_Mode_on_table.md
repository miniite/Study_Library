---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/compatibility_mode/03_Enable_Compatibility_Mode_on_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compatibility Mode - Enable Compatibility Mode on tables

[← Prerequisites](<02_Prerequisites.md>) · [Monitor data and metadata generation status →](<04_Monitor_data_and_metadata_generati.md>) · section 3/6 of [Compatibility Mode](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Use Compatibility Mode to read Unity Catalog managed tables, streaming tables, and materialized views from external Delta and Iceberg clients while maintaining optimal performance on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode](https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For streaming tables, materialized views, and managed shallow clones, set the following table properties at table creation time:

```sql
CREATE [STREAMING TABLE | MATERIALIZED VIEW | TABLE] my_catalog.my_schema.my_table
TBLPROPERTIES(
  'delta.universalFormat.enabledFormats' = 'compatibility',
  'delta.universalFormat.compatibility.location' = '<location>'
)
```

For Unity Catalog managed tables only, you can also enable Compatibility Mode when you alter an existing table:

```sql
-- For existing managed tables
ALTER TABLE my_catalog.my_schema.my_table SET TBLPROPERTIES(
  'delta.universalFormat.enabledFormats' = 'compatibility',
  'delta.universalFormat.compatibility.location' = '<location>'
)
```

It takes up to one hour to generate a compatibility version for the first time. You can [manually refresh](#manual-refresh) the table immediately to confirm that it's working.

Note

You must specify the full three-part table name (catalog.schema.table\_name). For example, for `users.john.my_table`, `users` is the catalog and `john` is the schema.

### Check if Compatibility Mode is enabled

To verify that Compatibility Mode is enabled on your table, check that the `delta.universalFormat.enabledFormats = 'compatibility'` table property exists. You can view this property in the Catalog Explorer UI on the details tab for your table.

You can also run the following SQL commands in a notebook:

```sql
DESC DETAIL my_catalog.my_schema.my_table
DESC EXTENDED my_catalog.my_schema.my_table
```

Look for these properties in the output:

- `delta.universalFormat.enabledFormats: "compatibility"` – Indicates that Compatibility Mode is enabled
- `delta.universalFormat.compatibility.location` – Shows the location of the Compatibility Mode version

### Configure refresh intervals

For Unity Catalog managed tables, you can configure how frequently the Compatibility Mode version is refreshed by setting the refresh interval:

```sql
-- Evaluate whether a refresh is needed after every commit (fastest)
ALTER TABLE my_catalog.my_schema.my_table SET TBLPROPERTIES(
  'delta.universalFormat.enabledFormats' = 'compatibility',
  'delta.universalFormat.compatibility.location' = '<location>',
  'delta.universalFormat.compatibility.targetRefreshInterval' = '0 MINUTES'
)

-- Refresh hourly (default)
ALTER TABLE my_catalog.my_schema.my_table SET TBLPROPERTIES(
  'delta.universalFormat.enabledFormats' = 'compatibility',
  'delta.universalFormat.compatibility.location' = '<location>',
  'delta.universalFormat.compatibility.targetRefreshInterval' = '1 HOUR'
)
```

The default refresh interval is `1 HOUR`. Setting the refresh interval below 1 hour isn't recommended, and won't make refreshes occur more frequently. The exception is when you set the refresh interval to `0 MINUTES`. In this case, Azure Databricks checks for changes after every commit and triggers a refresh if needed.

For streaming tables and materialized views, a refresh interval is not required. `0 MINUTES` is the default value.

Note

Changes that significantly impact refresh times (such as column renaming or enabling [type widening](<../../21_Tables/type_widening/_index.md>)) are performed hourly regardless of the target refresh interval.

### Manual refresh

To manually trigger a refresh of the compatibility version:

```sql
REFRESH [TABLE | STREAMING TABLE | MATERIALIZED VIEW] my_catalog.my_schema.my_table SYNC UNIFORM
```

Manual refresh is useful for testing that Compatibility Mode is working correctly, or to guarantee that your compatibility version is up-to-date before a subsequent read. However, waiting for the automatic refreshes can be more cost-effective.
