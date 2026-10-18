---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/files_recommendations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/files-recommendations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recommendations for files in volumes and workspace files

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/files/files-recommendations)

<!-- explainer:start -->
> **From Microsoft Learn** - Find storage recommendations for files in volumes and workspace files in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/files-recommendations](https://learn.microsoft.com/en-us/azure/databricks/files/files-recommendations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you upload or save data or files to Azure Databricks, you can choose to store these files using Unity Catalog volumes or workspace files. This article contains recommendations and requirements for using these locations. For more details on volumes and workspace files, see [What are Unity Catalog volumes?](<volumes/_index.md>) and [What are workspace files?](<workspace.md>).

Databricks recommends using Unity Catalog volumes to store data, libraries, and build artifacts. Store notebooks, SQL queries, and code files as workspace files. You can configure workspace file directories as Git folders to sync with remote Git repositories. See [Azure Databricks Git folders](<../23_Developers/repos.md>). Small data files used for test scenarios can also be stored as workspace files.

The tables below provide specific recommendations for files, depending on your type of file or feature needs.

## File types

The following table provides storage recommendations for file types. Databricks supports many file formats beyond what are provided in this table as examples.

| File type | Recommendation |
| --- | --- |
| Databricks objects, such as notebooks and queries | Store as workspace files |
| Structured data files, such as Parquet files and ORC files | Store in Unity Catalog volumes |
| Semi-structured data files, such as text files (`.csv`, `.txt`) and JSON files (`.json`) | Store in Unity Catalog volumes |
| Unstructured data files, such as image files (`.png`, `.svg`), audio files (`.mp3`), and document files (`.pdf`, `.docx`) | Store in Unity Catalog volumes |
| Raw data files used for adhoc or early data exploration | Store in Unity Catalog volumes |
| Operational data, such as log files | Store in Unity Catalog volumes |
| Large archive files, such as ZIP files (`.zip`) | Store in Unity Catalog volumes |
| Source code files, such as Python files (`.py`), Java files (`.java`), and Scala files (`.scala`) | Store as workspace files, if applicable, with other related objects, such as notebooks and queries. Databricks recommends managing these files in a [Git folder](<../23_Developers/repos.md>) for version control and change tracking of these files. |
| Build artifacts and libraries, such as Python wheels (`.whl`) and JAR files (`.jar`) | Store in Unity Catalog volumes |
| Configuration files | Store configuration files needed across workspaces in Unity Catalog volumes, but store them as workspace files if they are project files in a [Git folder](<../23_Developers/repos.md>). |

## Feature comparison

The following table compares the feature offerings of [workspace files](<workspace.md>) and Unity Catalog [volumes](<../27_Unity_Catalog/unity_catalog.md>).

| Feature | Workspace files | Unity Catalog volumes |
| --- | --- | --- |
| File access | Workspace files are only accessible to each other within the same workspace. | Files are globally accessible across workspaces. |
| Programmatic access | Files can be accessed using:   - Spark APIs - [FUSE](<files_9adc0c/_index.md>) - [dbutils](<../23_Developers/databricks_utils/04_File_system_utility_dbutils_fs.md#file-system-utility-dbutilsfs>) - [REST API](https://docs.databricks.com/api/workspace/workspace) - [Databricks SDKs](<../23_Developers/sdks.md>) - [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/fs-commands) | Files can be accessed using:   - Spark APIs - [FUSE](<files_9adc0c/_index.md>) - [dbutils](<../23_Developers/databricks_utils/04_File_system_utility_dbutils_fs.md#file-system-utility-dbutilsfs>) - [REST API](https://docs.databricks.com/api/workspace/files) - [Databricks SDKs](<../23_Developers/sdks.md>) - [Databricks SQL Connectors](<../23_Developers/sql_drivers_tools.md>) - [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/fs-commands) - [Databricks Terraform Provider](<../23_Developers/terraform/_index.md>) |
| Declarative Automation Bundles | By default, all files in a bundle, which includes libraries and Databricks objects such as notebooks and queries, are deployed securely as workspace files. Permissions are defined in the bundle configuration. | Bundles can be customized to include libraries already in volumes when the libraries exceed the size limit of workspace files. See [Declarative Automation Bundles library dependencies](<../23_Developers/library_dependencies/_index.md>). |
| File permission level | Permissions are at the Git-folder level if the file is in a [Git folder](<../23_Developers/repos.md>), otherwise permissions are set at the file level. | Permissions are at the volume level. |
| Permissions management | Permissions are managed by workspace [ACLs](<../26_Security_compliance/access_control/_index.md>) and are limited to the containing workspace. | Metadata and permissions are [managed by Unity Catalog](<../27_Unity_Catalog/manage_privileges/_index.md>). These permissions are applicable across all workspaces that have access to the catalog. |
| External storage mount | Does not support mounting external storage | Provides the option to point to pre-existing datasets on external storage by creating an external volume. See [What are Unity Catalog volumes?](<volumes/_index.md>). |
| UDF support | Not supported | Writing from UDFs is supported using Volumes FUSE |
| File size | Store smaller files less than 500MB, such as source code files (`.py`, `.md`, `.yml`) needed alongside notebooks. | Store very large data files at limits determined by cloud service providers. |
| Upload & download | Support for upload and download up to 500MB. | Support for upload and download up to 5 GB. To upload local files to a volume, see [Work with files in Unity Catalog volumes](<volume_files/_index.md>). To download files from the internet into a volume, see [Download data from the internet](<download_internet_files.md>). |
| Table creation support | Tables cannot be created with workspace files as the location. | Create tables from files in a volume by running `COPY INTO`, Auto Loader, or other options described in [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/). |
| Directory structure & file paths | Files are organized in nested directories, each with its own permission model:   - User home directories, one for each user and service principal in the workspace - Git folders - Shared | Files are organized in nested directories inside a volume See [Access data in Unity Catalog](<paths.md#access-data>). |
| File history | Use [Git folder](<../23_Developers/repos.md>) within workspaces to track file changes. | Audit logs are available. |
