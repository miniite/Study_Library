---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts/11_Benefits_of_ABAC"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC) - Benefits of ABAC

[← Separation of duties and permissions](<10_Separation_of_duties_and_permissio.md>) · [overview ↑](<_index.md>) · section 11/11 of [Core concepts for attribute-based access control (ABAC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Reusable policies based on attributes:** A single policy can apply to multiple data objects that match the same attribute-based conditions, rather than being tied to one specific object.
- **Automatic application to new objects:** When new data objects are created within scope and tagged with the relevant attributes, existing ABAC policies apply without additional configuration. Policies act like future grants, which means that access controls apply automatically as new data is created and tagged appropriately.
- **Consistent enforcement within a scope:** Policies attached at the catalog or schema level are evaluated dynamically against matching data objects in that scope, which removes differences in how similar data is filtered or masked.
- **Lower ongoing maintenance:** Changes can be made by updating policy logic or governed tags, rather than revisiting each individual object as is required with table-level row filters and column masks.
- **Centralized governance:** Because policies can be defined once and applied across many matching data objects, governance teams can manage controls across larger parts of the data estate with fewer policy definitions.

## Additional resources

- [Governed tags](<../governed_tags/_index.md>)
- [CREATE POLICY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-policy)
- [Manage privileges in Unity Catalog](<../manage_privileges/_index.md>)
- [Row filters and column masks](<../filters_and_masks/_index.md>)
- [Audit log system table reference](<../../25_Administration/audit_logs.md>)
- [Requirements, quotas, and limitations for row filter and column mask policies](<../requirements_2c7fc2/_index.md>)
