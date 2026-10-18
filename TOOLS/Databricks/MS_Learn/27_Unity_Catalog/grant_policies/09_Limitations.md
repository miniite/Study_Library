---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/grant_policies/09_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC GRANT policies - Limitations

[← Best practices](<08_Best_practices.md>) · [overview ↑](<_index.md>) · section 9/9 of [ABAC GRANT policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Azure Databricks Unity Catalog ABAC GRANT policies dynamically grant privileges on supported securable types based on governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- The `CREATE MODEL` and `CREATE MODEL VERSION` privileges are not supported by `GRANT` policies and must be granted directly. For the privileges supported for `MODEL`, see [supported types and privileges](#supported-types).
- `ALL_PRIVILEGES`, `MANAGE`, and `MODIFY` are not supported by GRANT policies.
- The prerequisite permissions `USE SCHEMA` and `USE CATALOG`, which a user needs to access a securable, are not supported by `GRANT` policies and must be granted directly.
- A policy can be attached to the catalog or the schema, not to an individual securable object.
- Privileges granted by a GRANT policy are not returned by `SHOW GRANTS`.
- Deleting a model or a model version is not covered by GRANT policies. See [Manage model lifecycle in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>) for how to delete model versions and models.
- You cannot use Delta Sharing to share models that have GRANT policies defined on them. Delta Sharing does not support sharing model services, model provider services, MCP services, or agent services, regardless of whether a GRANT policy applies.

## More information

See also [Manage privileges in Unity Catalog](<../manage_privileges/_index.md>).
