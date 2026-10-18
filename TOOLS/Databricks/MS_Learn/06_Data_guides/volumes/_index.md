---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volumes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are Unity Catalog volumes?

**Learn page, split into 5 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/volumes/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Unity Catalog volumes govern access to non-tabular data, with managed and external options for different storage needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/](https://learn.microsoft.com/en-us/azure/databricks/volumes/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Volumes are Unity Catalog objects that enable governance over non-tabular datasets. Volumes represent a logical volume of storage in a cloud object storage location. Volumes provide capabilities for accessing, storing, governing, and organizing files.

While tables govern tabular data, volumes govern non-tabular data of any format, including structured, semi-structured, or unstructured.

Note

Available in Beta, use the `FILE` type to reference files stored in volumes as values in a table. See [FILE type and unstructured data](<../file/_index.md>).

Databricks recommends using volumes to govern access to all non-tabular data. Volumes are available in two types:

- **Managed volumes:** For simple Databricks-managed storage.
- **External volumes:** For adding governance to existing cloud object storage locations.

Note

To store your own files for personal or exploratory work without first creating a catalog, schema, and volume, you can use My Files, a per-user volume. My Files is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Store files in My Files](https://learn.microsoft.com/en-us/azure/databricks/volumes/my-files).

## Sections (read in order)

1. [Use cases for volumes](<01_Use_cases_for_volumes.md>)
2. [Managed versus external volumes](<02_Managed_versus_external_volumes.md>)
3. [Path for accessing files in a volume](<03_Path_for_accessing_files_in_a_volu.md>)
4. [Reserved paths for volumes](<04_Reserved_paths_for_volumes.md>)
5. [Limitations](<05_Limitations.md>)
