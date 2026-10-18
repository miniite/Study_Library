---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volume_files/02_Use_Catalog_Explorer"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files in Unity Catalog volumes - Use Catalog Explorer

[← Methods for managing files in volumes](<01_Methods_for_managing_files_in_volu.md>) · [Programmatically work with files in volumes →](<03_Programmatically_work_with_files_i.md>) · section 2/6 of [Work with files in Unity Catalog volumes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about how to manage files in Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files](https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Catalog Explorer has options for common file management tasks for files stored with Unity Catalog volumes.

To interact with files in a volume, do the following:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Search or browse for the volume that you want to work with and select it.

For details on creating and managing volumes, see [Create and manage Unity Catalog volumes](<../utility_commands.md>).

### Upload files to a volume

You can upload files of any format—structured, semi-structured, or unstructured—to a volume. Volumes support files up to the maximum size supported by the underlying cloud storage. However, when you upload files to a volume through the Azure Databricks UI, there's a 5 GB file size limit. To upload files larger than 5 GB, use the Databricks SDK for Python. For details, see [Manage files in Unity Catalog volumes](<../../23_Developers/sdk_python/06_Code_examples.md#manage-files-in-unity-catalog-volumes>).

#### Requirements

Before you upload to a volume, make sure you have the following:

- A workspace with Unity Catalog enabled
- `WRITE VOLUME` on the target volume
- `USE SCHEMA` on the parent schema
- `USE CATALOG` on the parent catalog

For details, see [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).

#### Upload steps

1. In the sidebar, click **New**, then **Add or upload data**.
2. Click **Upload files to a volume**.
3. Under **Files**, click **browse** or drag and drop files into the drop zone.
4. Under **Destination volume**, select a volume or directory, or paste a volume path.

If no volume exists in the target schema, you can create one by clicking **Create volume**. Within the volume, you can create a new directory.

Note

To upload your own files without first creating a catalog, schema, and volume, you can select My Files, a per-user volume, as the destination. My Files is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Store files in My Files](https://learn.microsoft.com/en-us/azure/databricks/volumes/my-files).



You can also access the upload UI in the following ways:

- In Catalog Explorer: **Add data** > **Upload files to a volume**
- From a notebook: **File** > **Upload files to volume**

#### Next steps

After you upload to a volume, you can do the following:

- Create a Unity Catalog managed table from the files. See [Create a table from data in a volume](#create-table).
- Use the files in ML and data science workloads
- Configure cluster libraries, notebook-scoped libraries, or job dependencies using the uploaded files
- Ingest data for engineering pipelines using [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/patterns) or [COPY INTO](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/copy-into/unity-catalog)
- Process files with [AI functions](<../../13_Develop_agents/ai_functions/_index.md>) such as [`ai_parse_document`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document)
- Set up [file arrival triggers](<../../07_Data_Engineering/file_arrival_triggers/_index.md>) in jobs

- Upload documents for use with [Knowledge Assistant](<../../13_Develop_agents/knowledge_assistant/_index.md>)

### Download files from a volume

To download files from a volume, do the following:

1. Select one or more files.
2. Click **Download** to download these files.

### Delete files from a volume

To delete files from a volume, do the following:

1. Select one or more files.
2. Click **Delete**.
3. Click **Delete** to confirm in the dialog that appears.

### Create a blank directory

To create a new directory in a volume, do the following:

1. On the volume overview tab, click **Create directory**.
2. Enter a directory name.
3. Click **Create**.

### Download a directory

To download a directory in a volume, do the following:

1. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu to the right of the directory.
2. Click **Download directory**.

The directory is downloaded as a ZIP file.

### Delete directories from a volume

To delete directories from a volume, do the following:

1. Select one or more directories.
2. Click **Delete**.
3. Click **Delete** to confirm in the dialog that appears.

### UI file management tasks for volumes

Click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) next to a file name to perform the following actions:

- Copy path
- Download file
- Delete file
- Create table

### Create a table from data in a volume

Azure Databricks provides a UI to create a Unity Catalog managed table from a file, files, or directory of files stored in a Unity Catalog volume.

You must have `CREATE TABLE` permissions in the target schema and have access to a running SQL warehouse.

1. Select one or more files or a directory. Files should have the same data layout.
2. Click **Create table**. The **Create table from volumes** dialog appears.
3. Use the provided dialog to review a preview of the data and complete the following configurations:

   - Choose to **Create new table** or **Overwrite existing table**
   - Select the target **Catalog** and **Schema**.
   - Specify the **Table name**.
   - (Optional) Override default column names and types, or choose to exclude columns.

   Note

   Click **Advanced attributes** to view additional options.
4. Click **Create table** to create the table with the specified attributes. Upon completion, Catalog Explorer displays the table details.
