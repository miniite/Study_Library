---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/38_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - MANAGE ACCESS CONTROL

[← Detailed Unity Catalog privileges reference - MANAGE](<37_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - MANAGE ALLOWLIST →](<39_Detailed_Unity_Catalog_privileges.md>) · section 38/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 38/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

`MANAGE ACCESS CONTROL` can be *denied*, through an [ABAC DENY policy](<../deny_policies/_index.md>), but not granted. For details, see [ABAC DENY policies (Beta)](<../deny_policies/_index.md>).

Allows a user to manage access control on an object without granting the full `MANAGE` privilege. A [child privilege](<../permissions_concepts/_index.md>) of `MANAGE`, it grants a subset of `MANAGE`'s capabilities, including:

- Granting and revoking privileges
- Transferring ownership
- Creating and managing [attribute-based access control (ABAC)](<../abac.md>) policies
- Configuring [access request destinations](<../access_request_destinations.md>)
- Managing [workspace-catalog bindings](<../workspace_catalog_binding.md>), when granted on a catalog
