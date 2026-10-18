---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/grant_policies/03_How_GRANT_policies_interact_with_d"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC GRANT policies - How GRANT policies interact with direct grants

[← Supported securable types and privileges](<02_Supported_securable_types_and_priv.md>) · [Create a GRANT policy →](<04_Create_a_GRANT_policy.md>) · section 3/9 of [ABAC GRANT policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Azure Databricks Unity Catalog ABAC GRANT policies dynamically grant privileges on supported securable types based on governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The effective privileges on an object are the union of direct grants and any applicable GRANT policies. This union logic applies to every supported type and privilege in [supported types and privileges](#supported-types). The following example uses `EXECUTE` on a model. A principal holds `EXECUTE` on a model when any of the following is true:

- A GRANT policy attached to the model's catalog or schema lists the principal in `TO` (and not in `EXCEPT`), and the policy's `WHEN` condition matches the tags on the model.
- A direct `GRANT EXECUTE` on the model, its schema, or its catalog is in effect for that principal, whether granted directly, through group membership, or through other administrative privileges.

Because access is the union of these sources, a more selective GRANT policy does not mean that an excluded principal lacks `EXECUTE`. The principal can still hold the privilege through a direct grant on the model, or its parent schema or catalog. If you intend to use GRANT policies as the primary way to control `EXECUTE` on models, first determine whether any direct grants already in place might override the policy:

- Use [`SHOW EFFECTIVE POLICIES ON SCHEMA <parent_schema>`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-policies) (or `ON CATALOG <parent_catalog>`) to list every GRANT policy whose scope covers the models in that schema or catalog. `SHOW EFFECTIVE POLICIES` does not support `ON MODEL` directly. The equivalent REST API is `GET /api/2.1/unity-catalog/policies/{on_securable_type}/{on_securable_fullname}?include_inherited=true` (Python SDK: `w.policies.list_policies(..., include_inherited=True)`).
- Use `SHOW GRANTS` on the model and its ancestors to enumerate direct grants. The equivalent REST API for direct grants on a securable object is `GET /api/2.1/unity-catalog/permissions/{securable_type}/{full_name}` (Python SDK: `w.grants.get(...)`); for the union of direct and inherited grants, use `GET /api/2.1/unity-catalog/effective-permissions/{securable_type}/{full_name}` (Python SDK: `w.grants.get_effective(...)`).
