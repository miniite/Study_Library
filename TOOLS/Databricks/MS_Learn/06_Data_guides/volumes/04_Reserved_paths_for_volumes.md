---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volumes/04_Reserved_paths_for_volumes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are Unity Catalog volumes? - Reserved paths for volumes

[← Path for accessing files in a volume](<03_Path_for_accessing_files_in_a_volu.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [What are Unity Catalog volumes?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how Unity Catalog volumes govern access to non-tabular data, with managed and external options for different storage needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/](https://learn.microsoft.com/en-us/azure/databricks/volumes/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Volumes introduces the following reserved paths used for accessing volumes:

- `dbfs:/Volumes`
- `/Volumes`

Note

Paths are also reserved for potential typos for these paths from Apache Spark APIs and `dbutils`, including `/volumes`, `/Volume`, `/volume`, whether or not they are preceded by `dbfs:/`. The path `/dbfs/Volumes` is also reserved, but can't be used to access volumes.

Volumes are only supported on Databricks Runtime 13.3 LTS and above. In Databricks Runtime 12.2 LTS and below, operations against `/Volumes` paths might succeed, but they can only write data to ephemeral storage disks attached to compute clusters rather than persisting data to Unity Catalog volumes as expected.

Important

If you have pre-existing data stored in a reserved path on the DBFS root, file a support ticket to gain temporary access to this data to move it to another location.

## Compute requirements

When you work with volumes, you must use a SQL warehouse or a cluster running Databricks Runtime 13.3 LTS or above, unless you're using Azure Databricks UIs such as Catalog Explorer.

For information about storing DataFrame checkpoints in volumes, see [DataFrame checkpoints in volumes](<../volume_files/_index.md>).
