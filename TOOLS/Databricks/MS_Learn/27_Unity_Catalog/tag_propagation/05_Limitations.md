---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tag_propagation/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tag propagation - Limitations

[← Enable tag propagation for a governed tag](<04_Enable_tag_propagation_for_a_gover.md>) · [overview ↑](<_index.md>) · section 5/5 of [Tag propagation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how tag propagation automatically applies governed tags to derived tables and views based on lineage, keeping classification and ABAC consistent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tag propagation has the following limitations:

- Propagation is asynchronous. It runs shortly after an operation completes, so propagated tags usually appear within minutes, but ABAC policies that reference a propagated tag are not enforced on the derived object until the tag appears.
- Propagation is supported on serverless compute only. Classic compute is not supported.
- Only governed tags, including system tags, are propagated. Custom, ungoverned tags are not propagated.
- Propagation is supported for the table securable type only, including its table-level and column-level tags. Volumes and other Unity Catalog securables are not supported.
- Propagation is not supported for streaming tables or materialized views created by [Lakeflow Declarative Pipelines](<../../07_Data_Engineering/ldp.md>).
- A single object can have a maximum of 50 tags, including propagated tags. Propagation does not exceed this limit.

## Additional resources

- [Governed tags](<../governed_tags/_index.md>)
- [Manage permissions on governed tags](<../manage_permissions.md>)
- [Data Classification](<../data_classification/_index.md>)
- [Attribute-based access control in Unity Catalog](<../abac.md>)
