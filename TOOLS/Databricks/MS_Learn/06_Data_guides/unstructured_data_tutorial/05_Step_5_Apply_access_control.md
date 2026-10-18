---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unstructured_data_tutorial/05_Step_5_Apply_access_control"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with unstructured data in volumes - Step 5: Apply access control

[← Step 4: Query and process files](<04_Step_4_Query_and_process_files.md>) · [Step 6: Set up incremental ingestion →](<06_Step_6_Set_up_incremental_ingestio.md>) · section 5/8 of [Work with unstructured data in volumes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to store, query, process, and share unstructured data files using Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial](https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Control who can read and write files in your volumes. To learn more about managing privileges in Unity Catalog, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

### Step 5.1: Grant access

#### SQL

```sql
-- Replace <user-or-group-name> with your workspace group or user name

-- Grant read access
GRANT READ VOLUME ON VOLUME unstructured_data_lab.raw.files_volume
TO `<user-or-group-name>`;

-- Grant read and write access
GRANT READ VOLUME, WRITE VOLUME ON VOLUME unstructured_data_lab.raw.files_volume
TO `<user-or-group-name>`;

-- Grant all privileges
GRANT ALL PRIVILEGES ON VOLUME unstructured_data_lab.raw.files_volume
TO `<user-or-group-name>`;
```

#### Python

```python
# Replace <user-or-group-name> with your workspace group or user name
spark.sql("""
    GRANT READ VOLUME ON VOLUME unstructured_data_lab.raw.files_volume
    TO `<user-or-group-name>`
""")

spark.sql("""
    GRANT READ VOLUME, WRITE VOLUME ON VOLUME unstructured_data_lab.raw.files_volume
    TO `<user-or-group-name>`
""")

spark.sql("""
    GRANT ALL PRIVILEGES ON VOLUME unstructured_data_lab.raw.files_volume
    TO `<user-or-group-name>`
""")
```

#### Catalog Explorer

1. Go to the **Permissions** tab on the volume page.
2. Click **Grant**.
3. Enter the email address for a user or the name of a group.
4. Select the permissions to grant.
5. Click **Confirm**.

### Step 5.2: View current privileges

#### SQL

```sql
SHOW GRANTS ON VOLUME unstructured_data_lab.raw.files_volume;
```

#### Python

```python
display(spark.sql("SHOW GRANTS ON VOLUME unstructured_data_lab.raw.files_volume"))
```

#### Catalog Explorer

The **Permissions** tab on the volume page shows which users and groups have access to the volume.
