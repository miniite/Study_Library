---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts/08_Policies_User_defined_functions_UD"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC) - Policies - User-defined functions (UDFs)

[← Policies - Context attribute functions (Beta)](<07_Policies_Context_attribute_functio.md>) · [Policies - Tag introspection functions →](<09_Policies_Tag_introspection_functio.md>) · section 8/11 of [Core concepts for attribute-based access control (ABAC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Row filter and column mask policies use user-defined functions (UDFs) to implement their filtering or masking logic. See [SQL and Python user-defined functions (UDFs) in Unity Catalog](<../../23_Developers/unity_catalog/_index.md>) for how to create and manage UDFs, and [Common patterns for row filtering and column masking](<../common_patterns/_index.md>) for examples.
