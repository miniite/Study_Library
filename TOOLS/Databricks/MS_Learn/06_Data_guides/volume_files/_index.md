---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volume_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files in Unity Catalog volumes

**Learn page, split into 6 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how to manage files in Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files](https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page has examples for managing files in Unity Catalog [volumes](<../volumes/_index.md>) for various user interfaces, tools, libraries, and languages.

Note

Available in Beta, use the `FILE` type to reference files in volumes as values in a table and apply table access controls to them. See [FILE type and unstructured data](<../file/_index.md>).

Databricks recommends using volumes for managing all access to non-tabular data in cloud object storage and for storing workload support files. Examples include the following:

- Data files for ingestion, such as CSV, JSON, and Parquet
- Text, image, and audio files for data science, ML, and AI workloads
- CSV or JSON artifacts written by Azure Databricks for integration with external systems
- Libraries, init scripts, and build artifacts

Volumes provide Portable Operating System Interface (POSIX)-style paths that work with Filesystem in Userspace (FUSE)-dependent tools and frameworks. This makes them ideal for machine learning frameworks and open source Python modules that require POSIX-style access. For detailed information about URI schemes, POSIX paths, and how they relate to volumes, see [Do I need to provide a URI scheme to access data?](<../files_9adc0c/_index.md>).

## Sections (read in order)

1. [Methods for managing files in volumes](<01_Methods_for_managing_files_in_volu.md>)
2. [Use Catalog Explorer](<02_Use_Catalog_Explorer.md>)
3. [Programmatically work with files in volumes](<03_Programmatically_work_with_files_i.md>)
4. [List and query files in volumes with SQL](<04_List_and_query_files_in_volumes_wi.md>)
5. [Manage files in volumes from external tools](<05_Manage_files_in_volumes_from_exter.md>)
6. [Limitations of working with files in volumes](<06_Limitations_of_working_with_files.md>)
