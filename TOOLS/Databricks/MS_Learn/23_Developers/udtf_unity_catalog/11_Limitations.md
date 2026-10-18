---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udtf_unity_catalog/11_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs) in Unity Catalog - Limitations

[← Practical examples - Example: Dynamic column projection from a table argument](<10_Practical_examples_Example_Dynamic.md>) · [overview ↑](<_index.md>) · section 11/11 of [Python user-defined table functions (UDTFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Learn how to register Python user-defined table functions (UDTFs) in Unity Catalog on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations apply to Unity Catalog Python UDTFs:

- [Unity Catalog service credentials](<../python_batch_udf/_index.md>) are not supported.
- [Custom dependencies](<../unity_catalog/_index.md>) are not supported.

## Additional resources

- [Session-scoped Python UDTFs](<../python_udtf/_index.md>)
- [Unity Catalog governed UDFs overview](<../unity_catalog/_index.md>)
