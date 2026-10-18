---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/export_workspace_data/06_Example_scripts_and_automation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Export workspace data - Example scripts and automation

[← Validate exported data](<05_Validate_exported_data.md>) · [overview ↑](<_index.md>) · section 6/6 of [Export workspace data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to export workspace configuration, data, and AI assets from Databricks for compliance, backup, and migration needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/export-workspace-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can automate workspace exports using scripts and scheduled jobs.

### Deep Clone export script

The following script exports Unity Catalog managed tables using `DEEP CLONE`. This code should be run in the source workspace to export a given catalog to an intermediate bucket. Update the `catalogs_to_copy` and `dest_bucket` variables.

```python
import pandas as pd

# define catalogs and destination bucket
catalogs_to_copy = ["my_catalog_name"]
dest_bucket = "<cloud-storage-path>://my-intermediate-bucket"
manifest_name = "manifest"

# initialize vars
system_info = sql("SELECT * FROM system.information_schema.tables")
copied_table_names = []
copied_table_types = []
copied_table_schemas = []
copied_table_catalogs = []
copied_table_locations = []

# loop through all catalogs to copy, then copy all non-system tables
# note: this would likely be parallelized using thread pooling in prod
for catalog in catalogs_to_copy:
  filtered_tables = system_info.filter((system_info.table_catalog == catalog) & (system_info.table_schema != "information_schema"))
  for table in filtered_tables.collect():
    schema = table['table_schema']
    table_name = table['table_name']
    table_type = table['table_type']
    print(f"Copying table {schema}.{table_name}...")
    target_location = f"{dest_bucket}/{catalog}_{schema}_{table_name}"
    sqlstring = f"CREATE TABLE delta.`{target_location}` DEEP CLONE {catalog}.{schema}.{table_name}"
    sql(sqlstring)

    # lists used to create manifest table DF
    copied_table_names.append(table_name)
    copied_table_types.append(table_type)
    copied_table_schemas.append(schema)
    copied_table_catalogs.append(catalog)
    copied_table_locations.append(target_location)

# create the manifest as a df and write to a table in dr target
# this contains catalog, schema, table and location
manifest_df = pd.DataFrame({"catalog": copied_table_catalogs,
                            "schema": copied_table_schemas,
                            "table": copied_table_names,
                            "location": copied_table_locations,
    "type": copied_table_types})

spark.createDataFrame(manifest_df).write.mode("overwrite").format("delta").save(f"{dest_bucket}/{manifest_name}")
display(manifest_df)
```

### Automation considerations

When automating exports:

- **Use scheduled jobs**: Create Azure Databricks jobs that run export scripts on a regular schedule.
- **Monitor export jobs**: Configure alerts to notify you if exports fail or take longer than expected.
- **Manage credentials**: Store cloud storage credentials and API tokens securely using Azure Databricks secrets. See [Secret management](<../secrets/_index.md>).
- **Version exports**: Use timestamps or version numbers in export paths to maintain historical exports.
- **Clean up old exports**: Implement retention policies to delete old exports and manage storage costs.
- **Incremental exports**: For large workspaces, consider implementing incremental exports that only export changed data since the last export.
