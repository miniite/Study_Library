---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/upgrade/06_Migrate_files_stored_in_DBFS"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade an Azure Databricks workspace to Unity Catalog - Migrate files stored in DBFS

[← Update queries and jobs to work with your upgraded tables and paths to data](<05_Update_queries_and_jobs_to_work_wi.md>) · [Migrate workspace assets from DBFS →](<07_Migrate_workspace_assets_from_DBFS.md>) · section 6/9 of [Upgrade an Azure Databricks workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Learn how to upgrade legacy Azure Databricks workspaces to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you have raw files such as Parquet, CSV, JSON, or images stored in DBFS root (for example, under `/FileStore` or other DBFS root directories) or in cloud storage mounted to DBFS (under `/mnt/...`), migrate them using Unity Catalog [volumes](<../../06_Data_guides/volumes/_index.md>), and access them using [external locations](<../../06_Data_guides/cloud_storage/_index.md>).

The following steps describe how to migrate files from DBFS to Unity Catalog volumes. For more information about when to use volumes versus workspace files, see [Recommendations for files in volumes and workspace files](<../../06_Data_guides/files_recommendations.md>).

### Set up an external location

To register the assets in Unity Catalog, set up a Unity Catalog external location for the cloud storage container or path where the files currently reside. You can do this using Catalog Explorer, SQL commands, Terraform, or the Azure Databricks CLI.

For detailed instructions, see [Connect to cloud object storage using Unity Catalog](<../../06_Data_guides/cloud_storage/_index.md>).

### Create a volume

Unity Catalog volumes provide a governed way to organize files. Databricks recommends using volumes to govern all non-tabular data. You can create an external volume in a schema that refers to a subpath of your external location. For example:

```sql
USE CATALOG main;
USE SCHEMA data;
CREATE EXTERNAL VOLUME IF NOT EXISTS raw_files
LOCATION 'my_data_loc/csv-files/';
```

All files under that path are now accessible through the external location and governed by Unity Catalog permissions.

For more information, see [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>).

### Copy files from DBFS root

If your files were previously stored in DBFS root, copy them to the cloud storage path. For example, in a notebook:

```python
dbutils.fs.cp(
  "dbfs:/FileStore/tables/data.csv",
  "/Volumes/main/data/raw_files/data.csv"
)
```

Tip

If you have a large number of files or files larger than a few GB, consider using the Azure Databricks CLI or a distributed copy using Apache Spark to parallelize the move. The [Azure Databricks CLI `fs cp` command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/fs-commands) can recursively copy directories.

### Verify migrated files

After migrating, list and read files from volumes using standard commands:

```python
# List files in the volume
dbutils.fs.ls("/Volumes/main/data/raw_files/")

# Read a CSV file into a DataFrame
df = spark.read.option("header", True).csv(
  "/Volumes/main/data/raw_files/2024-01-01-data.csv"
)
```

This code requires appropriate Unity Catalog permissions on the volume or external location and a compute resource that supports Unity Catalog. Unity Catalog enforces that the principal reading the file has `READ` permission on the volume or external location.

### Clean up DBFS mounts

After verifying that the files in the new location are accessible, unmount old DBFS mount points to prevent confusion or accidental use:

```python
dbutils.fs.unmount("/mnt/oldpath")
```

Consider locking down or deleting data in DBFS root if it has been moved, because leaving copies can lead to inconsistent updates or security risks.
