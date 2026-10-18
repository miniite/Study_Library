---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg_reads/03_Enable_Iceberg_reads"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read Delta Lake tables with Iceberg clients - Enable Iceberg reads

[← Requirements](<02_Requirements.md>) · [Iceberg metadata generation →](<04_Iceberg_metadata_generation.md>) · section 3/9 of [Read Delta Lake tables with Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Delta Lake tables on Azure Databricks can generate Iceberg metadata automatically, allowing Iceberg clients to read Delta Lake data without rewriting files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads](https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Enabling Iceberg reads adds the `IcebergCompatV2` write protocol feature and upgrades the writer protocol. Only clients that support this table feature can write to the table. This might affect compatibility with external Delta Lake clients. See [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>).

When you first enable Iceberg reads, asynchronous metadata generation begins. This task must complete before external clients can query the table using Iceberg. See [Check Iceberg metadata generation status](#status).

For a list of limitations, see [Limitations](#limits).

### During table creation

Column mapping is enabled automatically when you enable Iceberg reads during table creation:

```sql
CREATE TABLE T(c1 INT) TBLPROPERTIES(
  'delta.columnMapping.mode' = 'id',
  'delta.enableIcebergCompatV2' = 'true',
  'delta.universalFormat.enabledFormats' = 'iceberg');
```

Databricks recommends you set `delta.columnMapping.mode` = `id` for compatibility purposes. See [Rename and drop columns with Delta Lake column mapping](<../column_mapping.md>).

### On an existing table

To enable Iceberg reads on an existing table on Databricks Runtime 15.4 LTS and above:

```sql
ALTER TABLE table_name SET TBLPROPERTIES(
  'delta.columnMapping.mode' = 'name',
  'delta.enableIcebergCompatV2' = 'true',
  'delta.universalFormat.enabledFormats' = 'iceberg');
```

For details on the `name` column mapping mode, see [Column mapping modes](<../column_mapping.md#modes>).

### Enable or upgrade Iceberg read support using `REORG`

Use `REORG` to enable Iceberg reads if any of the following are true:

- You enabled deletion vectors on your table.
- You previously enabled the `IcebergCompatV1` version of UniForm Iceberg.
- You need to read from Iceberg engines that don't support Hive-style Parquet files, such as Athena or Redshift.

To enable Iceberg reads and rewrite underlying data files, use `REORG` like the following example:

```sql
REORG TABLE table_name APPLY (UPGRADE UNIFORM(ICEBERG_COMPAT_VERSION=2));
```

### Verify that Iceberg reads are enabled

Use `DESCRIBE EXTENDED` to verify that Iceberg reads are enabled for your table:

```sql
DESCRIBE EXTENDED catalog_name.schema_name.table_name;
```

Look for the **Delta Uniform Iceberg** section in the output. If this section is present, Iceberg reads are enabled on your table.

Alternatively, you can use `SHOW TBLPROPERTIES`:

```sql
SHOW TBLPROPERTIES catalog_name.schema_name.table_name;
```

Check for the following properties:

- `delta.enableIcebergCompatV2 = true`
- `delta.universalFormat.enabledFormats = iceberg`

If both properties are present with these values, Iceberg reads are enabled.

## Turn off Iceberg reads

You can turn off Iceberg reads by unsetting the `delta.universalFormat.enabledFormats` table property:

```sql
ALTER TABLE table_name UNSET TBLPROPERTIES ('delta.universalFormat.enabledFormats');
```

Upgrades to Delta Lake reader and writer protocol versions can't be undone. See [Delta Lake feature compatibility and protocols](<../feature_compatibility/_index.md>).
