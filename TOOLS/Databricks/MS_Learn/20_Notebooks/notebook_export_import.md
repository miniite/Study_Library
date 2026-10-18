---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_export_import"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-export-import"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Import and export Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-export-import)

<!-- explainer:start -->
> **From Microsoft Learn** - Import and export Databricks notebooks in source, HTML, DBC, IPYNB, and RMarkdown formats, and convert script files to notebooks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-export-import](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-export-import); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks can import and export notebooks in multiple formats, convert script files into notebooks, and export entire folders as a ZIP archive.

## Supported notebook formats

Databricks can import and export notebooks in the following formats:

- Source file: A file containing only source code statements with the extension `.scala`, `.py`, `.sql`, or `.r`.
- HTML: An Azure Databricks notebook with the extension `.html`.
- Databricks `.dbc` archive.
- IPython notebook: A [Jupyter notebook](https://jupyter-notebook.readthedocs.io/en/stable/) with the extension `.ipynb`.
- RMarkdown: An [R Markdown document](https://rmarkdown.rstudio.com/) with the extension `.Rmd`.

## Import a notebook

You can import an external notebook from a URL or a file. You can also import a ZIP archive of notebooks [exported in bulk](#export-all-notebooks-in-a-folder) from an Azure Databricks workspace.

1. Click ![Notebook icon.](<../_media/notebookicon_17a6eb_3395a3.svg>) **Workspace** in the sidebar. Do one of the following:
   - Right-click on a folder and select **Import**.
   - To import a notebook at the top level of the current workspace folder, click the kebab menu at the upper right and select **Import**.
2. Specify the URL or browse to a file containing a supported external format or a ZIP archive of notebooks exported from an Azure Databricks workspace.
3. Click **Import**.
   - If you choose a single notebook, it is exported in the current folder.
   - If you choose a DBC or ZIP archive, its folder structure is recreated in the current folder and each notebook is imported.

## Convert a file to a notebook

An asset in the workspace is identified as a notebook if it has an `.ipynb` extension, or contains the string `Databricks notebook source` in a comment in the first line and has one of the following extensions: `.py`, `.r`, `.scala`, `.sql`. Any write or rename of a notebook or file that changes these conditions, also changes the type of the notebook or file. For example, if you have a file `myfile.txt` that has `# Databricks notebook source` as the first line, renaming that file to `myfile.py` converts it into a notebook.

Note

Converting between file and notebook types can have unexpected results, as notebooks have a specific IPYNB or source format. See [Notebook formats](<notebook_format.md#source-control-notebook-formats>).

To convert Python, SQL, Scala, and R scripts to single-cell notebooks, add a comment to the first cell of the file:

### Python

```python
# Databricks notebook source
```

### SQL

```sql
-- Databricks notebook source
```

### Scala

```scala
// Databricks notebook source
```

### R

```r
# Databricks notebook source
```

To define cells in a script, use the special comment shown below. When you import the script to Databricks, cells are created as marked by the `COMMAND` lines shown.

### Python

```python
# COMMAND ----------
```

### SQL

```sql
-- COMMAND ----------
```

### Scala

```scala
// COMMAND ----------
```

### R

```r
# COMMAND ----------
```

## Export notebooks

Note

- When you export a notebook as HTML, IPython notebook (.ipynb), or archive (DBC), and you have not [cleared the command outputs](<notebook_outputs/_index.md>), the outputs are included in the export.
- For Python notebooks on serverless compute, you can include the base environment and dependencies in source file exports. See [Include the environment in source file exports](<../18_Compute/dependencies/_index.md>).

To export a notebook:

1. With the notebook open, click **File** in the notebook toolbar, then click **Export...**.
2. Select the export file type from the dropdown menu.
3. If you selected IPython notebook, HTML, or DBC archive as the export file type, you can choose to include cell outputs or not by selecting or clearing **Include outputs**.
4. Click **Export**.

To export all notebooks in a workspace folder as a ZIP archive:

1. Click ![Notebook icon.](<../_media/notebookicon_17a6eb_3395a3.svg>) **Workspace** in the sidebar.
2. Right-click the folder and select **Download as**.
3. Select the download format:

   - **DBC Archive (notebooks only)**: Export a Databricks archive, a binary format that includes metadata and notebook command outputs.
   - **Zip - Source (notebook + files only)**: Export a ZIP archive of notebook source files, which can be imported into an Azure Databricks workspace, used in a CI/CD pipeline, or viewed as source files in each notebook's default language. Notebook command outputs are not included.
   - **Zip - HTML (notebooks only)**: Export a ZIP archive of the notebooks in HTML format. Each notebook's HTML file can be imported into an Azure Databricks workspace or viewed as HTML. Notebook command outputs are included.
