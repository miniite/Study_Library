---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unstructured_data_tutorial/02_Step_2_Upload_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with unstructured data in volumes - Step 2: Upload files

[← Requirements + Step 1: Create a volume](<01_Requirements_Step_1_Create_a_volum.md>) · [Step 3: Query file metadata →](<03_Step_3_Query_file_metadata.md>) · section 2/8 of [Work with unstructured data in volumes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to store, query, process, and share unstructured data files using Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial](https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Upload files to your volume. For comprehensive file management examples, see [Work with files in Unity Catalog volumes](<../volume_files/_index.md>).

### Step 2.1: Upload files

You can use examples from `databricks-datasets` for this tutorial, or upload your own files using the Catalog Explorer UI.

Note

You can use the Python commands to copy files from `databricks-datasets` to your volume even if you're not familiar with Python. See [Manage Databricks notebooks](<../../20_Notebooks/notebooks_manage.md>) for instructions on running commands in notebooks.

#### Python

```python
# Upload a single image file
dbutils.fs.cp(
    "dbfs:/databricks-datasets/flower_photos/roses/10090824183_d02c613f10_m.jpg",
    "/Volumes/unstructured_data_lab/raw/files_volume/rose.jpg"
)

# Upload a single PDF file
dbutils.fs.cp(
    "dbfs:/databricks-datasets/COVID/CORD-19/2020-03-13/COVID.DATA.LIC.AGMT.pdf",
    "/Volumes/unstructured_data_lab/raw/files_volume/covid.pdf"
)

# Upload a directory
local_dir = "dbfs:/databricks-datasets/samples/data/mllib"
volume_path = "/Volumes/unstructured_data_lab/raw/files_volume/sample_files"

for file_info in dbutils.fs.ls(local_dir):
    source = file_info.path
    dest = f"{volume_path}/{file_info.name}"
    dbutils.fs.cp(source, dest, recurse=True)
    print(f"Uploaded: {file_info.name}")
```

#### Catalog Explorer

The Python code in the **Python** tab uploads two files (a JPG and a PDF) and a directory that includes `.txt` and `.csv` files. To upload files using Catalog Explorer:

1. From the volume page, click **Upload to this volume**.
2. In the **Upload files** dialog, under **Files**, click **browse** or drag and drop files into the drop zone.
3. Under **Destination volume**, verify that the volume you created in the previous step is selected.

### Step 2.2: Verify the upload

#### SQL

```sql
LIST '/Volumes/unstructured_data_lab/raw/files_volume/';
```

#### Python

```python
files = dbutils.fs.ls("/Volumes/unstructured_data_lab/raw/files_volume/")
for f in files:
    print(f"{f.name}\t{f.size} bytes")
```

#### Catalog Explorer

When files are uploaded, they appear on the volume page. Click a file name to see a preview, or click a directory to view individual files.

Alternative: Use the %fs magic command

Use the `%fs` magic command:

```text
%fs ls /Volumes/unstructured_data_lab/raw/files_volume/
```
