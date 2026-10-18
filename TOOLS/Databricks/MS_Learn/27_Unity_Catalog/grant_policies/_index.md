---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/grant_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC GRANT policies

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies)

<!-- explainer:start -->
> **From Microsoft Learn** - Azure Databricks Unity Catalog ABAC GRANT policies dynamically grant privileges on supported securable types based on governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

ABAC GRANT policies dynamically grant Unity Catalog privileges to securable objects whose governed tags match a condition. This page covers how to create, edit, list, and delete ABAC GRANT policies, how GRANT policies interact with direct grants, and the current scope and limitations.

You can create and manage ABAC GRANT policies using Catalog Explorer, SQL, or the REST API for any supported securable type.

For an overview of ABAC and core concepts, including governed tags and built-in functions such as `has_tag` and `has_tag_value`, see [Core concepts for attribute-based access control (ABAC)](<../core_concepts/_index.md>).

## Sections (read in order)

1. [Compute requirements + What is a GRANT policy](<01_Compute_requirements_What_is_a_GRA.md>)
2. [Supported securable types and privileges](<02_Supported_securable_types_and_priv.md>)
3. [How GRANT policies interact with direct grants](<03_How_GRANT_policies_interact_with_d.md>)
4. [Create a GRANT policy](<04_Create_a_GRANT_policy.md>)
5. [Edit a GRANT policy](<05_Edit_a_GRANT_policy.md>)
6. [Show policies](<06_Show_policies.md>)
7. [Describe a policy](<07_Describe_a_policy.md>)
8. [Best practices](<08_Best_practices.md>)
9. [Limitations](<09_Limitations.md>)
