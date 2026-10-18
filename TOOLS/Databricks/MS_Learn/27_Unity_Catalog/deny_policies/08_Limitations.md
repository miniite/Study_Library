---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/deny_policies/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC DENY policies (Beta) - Limitations

[← Considerations for data sharing](<07_Considerations_for_data_sharing.md>) · [overview ↑](<_index.md>) · section 8/8 of [ABAC DENY policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Azure Databricks Unity Catalog ABAC DENY policies (Beta) explicitly deny the MANAGE ACCESS CONTROL privilege on securable objects based on governed tags, always taking precedence over grants.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Only the `MANAGE ACCESS CONTROL` privilege can be denied. Other privileges, such as `SELECT` and `MODIFY`, are not supported by DENY policies.
- The `MANAGE ACCESS CONTROL` privilege can be denied, but not granted.
- A policy can be attached to a metastore (Beta), a catalog, or a schema, not to an individual securable object.
- A policy applies to one securable object type. To deny the privilege on more than one securable object type in the same scope, create a separate policy for each type, or create a policy `FOR SCHEMAS` so that `MANAGE ACCESS CONTROL` is denied on all object types within the schema.
- `SHOW GRANTS`, `GetPermissions`, and `GetEffectivePermissions` do not reflect DENY policies. To see the DENY policies in effect, use `SHOW EFFECTIVE POLICIES` on the object's catalog or schema.

## More information

- [ABAC GRANT policies](<../grant_policies/_index.md>)
- [Core concepts for attribute-based access control (ABAC)](<../core_concepts/_index.md>)
- [Manage privileges in Unity Catalog](<../manage_privileges/_index.md>)
