---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC)

**Learn page, split into 11 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Attribute-based access control (ABAC) is an access-control model that uses **governed tags** and policies to grant permissions based on object attributes rather than per-object grants. This page defines the building blocks: governed tags, the four ABAC policy types (row filter, column mask, GRANT, and DENY policies (Beta)), the permissions required to configure them, and the separation of duties ABAC enables across teams.

See [Attribute-based access control in Unity Catalog](<../abac.md>) for an overview of all ABAC topics, including tutorials, policy management, best practices, and limitations.

## Sections (read in order)

1. [What is ABAC?](<01_What_is_ABAC.md>)
2. [Governed tags](<02_Governed_tags.md>)
3. [Policies](<03_Policies.md>)
4. [Policies - Policy types](<04_Policies_Policy_types.md>)
5. [Policies - Conditions and built-in functions](<05_Policies_Conditions_and_built_in_f.md>)
6. [Policies - Identity attribute functions (Beta)](<06_Policies_Identity_attribute_functi.md>)
7. [Policies - Context attribute functions (Beta)](<07_Policies_Context_attribute_functio.md>)
8. [Policies - User-defined functions (UDFs)](<08_Policies_User_defined_functions_UD.md>)
9. [Policies - Tag introspection functions](<09_Policies_Tag_introspection_functio.md>)
10. [Separation of duties and permissions](<10_Separation_of_duties_and_permissio.md>)
11. [Benefits of ABAC](<11_Benefits_of_ABAC.md>)
