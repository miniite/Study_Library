---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unstructured_data_tutorial/01_Requirements_Step_1_Create_a_volum"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with unstructured data in volumes - Requirements + Step 1: Create a volume

[← overview](<_index.md>) · [Step 2: Upload files →](<02_Step_2_Upload_files.md>) · section 1/8 of [Work with unstructured data in volumes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to store, query, process, and share unstructured data files using Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial](https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- A Azure Databricks workspace with Unity Catalog enabled.
- `CREATE CATALOG` privilege on the metastore. See [Create catalogs](<../create_catalog/_index.md>). If you can't create a catalog, ask your admin for access or use an existing catalog where you have the `CREATE SCHEMA` privilege.
- Databricks Runtime 14.3 LTS and above.
- For AI functions: A workspace in a [supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support).
- For OpenSharing: `CREATE SHARE` and `CREATE RECIPIENT` privileges on the metastore. See [Share data and AI assets securely](<../../10_Data_sharing/data_sharing.md>).

Create a catalog, schema, and volume to store your files. For detailed volume management instructions, see [Create and manage Unity Catalog volumes](<../utility_commands.md>).

### Step 1.1: Create a catalog and schema

#### SQL

```sql
-- Create a catalog
CREATE CATALOG IF NOT EXISTS unstructured_data_lab;
USE CATALOG unstructured_data_lab;

-- Create a schema
CREATE SCHEMA IF NOT EXISTS raw;
USE SCHEMA raw;
```

#### Python

```python
spark.sql("CREATE CATALOG IF NOT EXISTS unstructured_data_lab")
spark.sql("USE CATALOG unstructured_data_lab")
spark.sql("CREATE SCHEMA IF NOT EXISTS raw")
spark.sql("USE SCHEMA raw")
```

#### Catalog Explorer

1. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar.
2. Click **Create** > **Create a catalog**.
3. Enter **unstructured\_data\_lab** as the **Catalog name**.
4. Click **Create**.
5. Click **View catalog**.

On the catalog page:

1. Click **Create schema**.
2. Enter **raw** as the **Schema name**.
3. Click **Create**.

### Step 1.2: Create a managed volume

#### SQL

```sql
CREATE VOLUME IF NOT EXISTS files_volume
COMMENT 'Volume for storing unstructured data files';
```

#### Python

```python
spark.sql("""
    CREATE VOLUME IF NOT EXISTS files_volume
    COMMENT 'Volume for storing unstructured data files'
""")
```

#### Catalog Explorer

On the schema page:

1. Click **Create** > **Volume**.
2. Enter **files\_volume** as the **Volume name**.
3. Verify that **Managed volume** is selected.
4. Click **Create**.
