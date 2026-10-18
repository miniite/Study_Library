---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volumes_076d91"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are volumes?

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/files/volumes)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn what Unity Catalog volumes are and how to work with files in them on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/volumes](https://learn.microsoft.com/en-us/azure/databricks/files/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Volumes are Unity Catalog objects that govern access to non-tabular data. They provide a logical layer over cloud object storage so you can store, organize, and manage files with centralized governance.

For comprehensive documentation on volumes, see [What are Unity Catalog volumes?](<volumes/_index.md>).

Unity Catalog supports two types of volumes:

- **Managed volumes:** Azure Databricks manages the lifecycle and cloud storage location
- **External volumes:** You control the cloud storage location and lifecycle

## What can you do with Unity Catalog volumes?

You can perform file management operations with volumes using multiple interfaces and tools:

- Upload, download, and browse files in Catalog Explorer. See [What is Catalog Explorer?](<catalog_explorer.md>).
  - To upload local files to a volume, see [Work with files in Unity Catalog volumes](<volume_files/_index.md>).
  - To download files from the internet into a volume, see [Download data from the internet](<download_internet_files.md>).
  - To store your own files without first creating a catalog, schema, and volume, use My Files, a per-user volume. My Files is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Store files in My Files](https://learn.microsoft.com/en-us/azure/databricks/volumes/my-files).
- Read and write data programmatically using Apache Spark, pandas, or SQL. See [Programmatically work with files in volumes](<volume_files/03_Programmatically_work_with_files_i.md#programmatically-work-with-files-in-volumes>).
- Manage files using `dbutils.fs`, magic commands, or bash shell commands. See [Utility commands for files in volumes](<volume_files/03_Programmatically_work_with_files_i.md#utility-commands-for-files-in-volumes>).

You can use volumes with Databricks features that require a file system path. Volumes give you a governed path that works consistently across users and workspaces. For example:

- Data ingestion: Use volumes as the source location for data ingestion. Start from files in a volume and ingest them into tables using:
  - `COPY INTO`: Load files from a volume into a table using SQL. See [`COPY INTO`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-copy-into).
  - Auto Loader: Incrementally ingest new files that arrive in a volume directory into a table. See [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/).
  - Spark read APIs: Use Spark read APIs (for example, `spark.read.load`) to load files from a volume path into a DataFrame and write them to a table. See [Programmatically work with files in volumes](<volume_files/03_Programmatically_work_with_files_i.md#programmatically-work-with-files-in-volumes>).
  - Databricks UI: Create a table directly from files stored in a volume. See [Create a table from data in a volume](<volume_files/_index.md>).
- Compute log delivery: Configure compute log delivery to write logs into a volume path, so log access is governed by Unity Catalog. See [Compute log delivery](<../18_Compute/configure/_index.md>).
- File arrival triggers: Use file arrival triggers to start Lakeflow Jobs when new files arrive in a volume. See [Trigger jobs when new files arrive](<../07_Data_Engineering/file_arrival_triggers/_index.md>).
- Cluster libraries: Install cluster libraries from a volume (JARs, wheels, `requirements.txt`), so library access is governed by Unity Catalog. See [Install libraries from a volume](<../18_Compute/volume_libraries.md>).
- Init scripts: Store and run cluster-scoped init scripts from a volume, so access to init scripts is governed by Unity Catalog. See [Cluster-scoped init scripts](<../18_Compute/cluster_scoped.md>).
- ML experiment artifacts: Store ML experiment artifacts (models, metrics, and output files) in a volume so access to your MLflow experiment outputs is governed by Unity Catalog. See [Organize training runs with MLflow experiments](<../15_Machine_learning/experiments/_index.md>).
