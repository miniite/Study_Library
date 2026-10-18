---
id: "TOOLS/Databricks/MS_Learn/21_Tables/type_widening/07_OpenSharing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Type widening - OpenSharing

[← Lakeflow pipelines](<06_Lakeflow_pipelines.md>) · [Limitations →](<08_Limitations.md>) · section 7/8 of [Type widening](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Delta Lake type widening on Azure Databricks allows you to change column data types to a wider type without rewriting data files, supporting manual and schema-evolution-driven type changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening](https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Support for Type Widening in OpenSharing is available in Databricks Runtime 16.1 and above.

Sharing a Delta Lake table with type widening enabled is supported in Databricks-to-Databricks OpenSharing. The provider and recipient must be on Databricks Runtime 16.1 or above.

To read change data feed from a Delta Lake table with type widening enabled using OpenSharing, you must set the response format to `delta`:

```scala
spark.read
  .format("deltaSharing")
  .option("responseFormat", "delta")
  .option("readChangeFeed", "true")
  .option("startingVersion", "<start version>")
  .option("endingVersion", "<end version>")
  .load("<table>")
```

Reading change data feed across type changes isn't supported. You must instead split the operation into two separate reads, one ending at the table version containing the type change, and the other starting at the version containing the type change.
