---
id: "TOOLS/Databricks/MS_Learn/23_Developers/supported_artifact_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/supported-artifact-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported asset types in Git folders

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/repos/supported-artifact-types)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about supported asset types in Git folders, including notebooks, files, queries, dashboards, and alerts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/supported-artifact-types](https://learn.microsoft.com/en-us/azure/databricks/repos/supported-artifact-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Git folders support version control for specific Azure Databricks asset types. When an asset type is supported in Git folders, you can commit it to a remote Git repository, track changes over time, and collaborate with other users through version control.

Note

Git folders are workspace folders. The files and notebooks in a Git folder are stored in the same location as other workspace assets. For more information about where Azure Databricks stores data, see [Where does Azure Databricks write data?](<../06_Data_guides/write_data.md>).

The following table describes the supported asset types and their requirements:

| Asset type | Details |
| --- | --- |
| **File** | Serialized data such as libraries, binaries, code, or images. See [What are workspace files?](<../06_Data_guides/workspace.md>). |
| **Notebook** | Notebook file formats supported by Azure Databricks. Git folders identify notebooks by file extension (`.ipynb`) or by a special marker in the file content, such as a `# Databricks notebook source` comment at the beginning of `.py` files. Notebooks aren't serialized like other file types. See [Notebook formats](#notebook-formats). |
| **Folder** | A logical grouping of files that appears as a folder in the Azure Databricks workspace and CLI. |
| **Query** (Public Preview) | Azure Databricks SQL queries saved as `.dbquery.ipynb` files. Requires the [new SQL editor](<../09_Data_warehousing/sql_editor.md>). You can't commit queries created with the legacy SQL editor. |
| **Dashboard** (Public Preview) | Azure Databricks AI/BI dashboard drafts saved as `.lvdash.json` files. Publishing and scheduling configurations aren't tracked. |
| **Alert** (Public Preview) | Alerts saved as `.dbalert.json` files. Git folders track alert schedules, but cloned alerts start paused and you must resume them manually. |

### File naming requirements

When you work with assets in Git folders, follow these file naming rules:

- **Unique notebook names**: A folder can't contain a notebook with the same name as another notebook, file, or folder, even with different extensions. For example, a source-format notebook `test1.py` and a notebook in `.ipynb` format can't coexist because both serialize to `test1`.
- **No forward slashes**: File names can't contain the `/` character. For example, `i/o.py` isn't a valid file name.
- **Maximum name length**: Each file or folder name in a path can't exceed 255 bytes.

If you violate these rules, Git operations fail with an error message. To resolve the error, rename the conflicting files in your repository.

## Unsupported asset types

The following asset types aren't supported in Git folders:

- [Legacy alerts](<../09_Data_warehousing/legacy/_index.md>)
- [MLflow experiments](<limits/_index.md>)
- [Genie Agents](<../11_Genie/genie_agents.md>)

Note

You can move unsupported assets into a Git folder, but you can't commit changes to the remote repository.

## Notebook formats

For information about notebook formats for source control, see [Notebook formats](<../20_Notebooks/notebook_format.md#source-control-notebook-formats>).
