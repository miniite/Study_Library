---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volumes/03_Path_for_accessing_files_in_a_volu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are Unity Catalog volumes? - Path for accessing files in a volume

[← Managed versus external volumes](<02_Managed_versus_external_volumes.md>) · [Reserved paths for volumes →](<04_Reserved_paths_for_volumes.md>) · section 3/5 of [What are Unity Catalog volumes?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how Unity Catalog volumes govern access to non-tabular data, with managed and external options for different storage needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/](https://learn.microsoft.com/en-us/azure/databricks/volumes/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Volumes sit at the third level of the Unity Catalog three-level namespace (`catalog.schema.volume`):

![Unity Catalog object model diagram, focused on volume](<../../_media/object_model_volume_6141cd_a4696e.png>)

The path to access volumes is the same whether you use Apache Spark, SQL, Python, or other languages and libraries. This differs from legacy access patterns for files in object storage bound to an Azure Databricks workspace.

The path to access files in volumes uses the following format:

```
/Volumes/<catalog>/<schema>/<volume>/<path>/<file-name>
```

Azure Databricks also supports an optional `dbfs:/` scheme when working with Apache Spark, so the following path also works:

```
dbfs:/Volumes/<catalog>/<schema>/<volume>/<path>/<file-name>
```

The `/<catalog>/<schema>/<volume>` portion of the path maps to the three Unity Catalog object names for the file. These directories are read-only and managed automatically by Unity Catalog. You can't create or delete them with filesystem commands.

Note

You can also access data in external volumes using cloud storage URIs.
