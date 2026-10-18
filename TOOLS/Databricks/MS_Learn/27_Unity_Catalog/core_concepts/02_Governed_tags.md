---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts/02_Governed_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC) - Governed tags

[← What is ABAC?](<01_What_is_ABAC.md>) · [Policies →](<03_Policies.md>) · section 2/11 of [Core concepts for attribute-based access control (ABAC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Unity Catalog, attributes are implemented as [governed tags](<../governed_tags/_index.md>). Governed tags are key-value pairs defined at the account level and applied to Unity Catalog securable objects such as catalogs, schemas, tables, columns, models, and volumes, in addition to workspace objects. They represent characteristics such as sensitivity, classification, or business domain.

By default, securables inherit tags from their parent catalog or schema. You can override inherited tags at every level except the column level: column tags do not inherit from the parent table and must be applied directly.

![Governed tags hierarchy diagram](<../../_media/governed_tags_hierarchy_805923_cef14a.png>)

Governed tags can be referenced in [policy](#policies) conditions using built-in functions like `has_tag()` and `has_tag_value()`, which check whether a given tag is present on the target data object, either directly or through tag inheritance.

Governed tags are defined at the account level. This means that you can use the same tag taxonomy across your entire data estate in an account, including across multiple metastores.

For more information, see [Governed tags](<../governed_tags/_index.md>) and [Apply tags to Unity Catalog securable objects](<../../06_Data_guides/tags/_index.md>).
