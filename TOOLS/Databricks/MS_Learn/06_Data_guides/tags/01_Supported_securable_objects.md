---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/tags/01_Supported_securable_objects"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply tags to Unity Catalog securable objects - Supported securable objects

[← overview](<_index.md>) · [Governed tags →](<02_Governed_tags.md>) · section 1/6 of [Apply tags to Unity Catalog securable objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to apply tags in Unity Catalog. Tagging is useful for organizing and categorizing securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags](https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Securable object tagging is supported on catalogs, schemas, tables, table columns, volumes, views, functions, registered models, model versions, secrets, external metadata objects, and services (model services, model provider services, MCP services, and agent services). For more information about securable objects, see [Securable objects in Unity Catalog](<../../27_Unity_Catalog/privileges_reference/_index.md>).

Important

Tagging on [external metadata](<../../27_Unity_Catalog/securable_objects/13_External_location.md#external-metadata>) objects is in Public Preview. SQL support for tagging external metadata requires Databricks Runtime 18.2 or above.

You can also apply tags to dashboards, Genie Agents, Databricks apps, and notebooks. See [Manage dashboard tags](<../../16_Business_intelligence/settings.md#tags>), [Add tags](<../../11_Genie/set_up/_index.md>), [Apply tags to Databricks apps](<../../19_Apps/tags.md>), and [Apply tags to notebooks](<../../20_Notebooks/notebook_tags.md>).

## Implicit tag inheritance in ABAC policies

When evaluating [attribute-based access control](<../../27_Unity_Catalog/abac.md>) (ABAC) policies, tags applied at one level of the Unity Catalog object model automatically apply to all objects beneath it. For example, if you tag a catalog, all its schemas and tables implicitly inherit the tag. However, tags don't inherit to the column level.

Implicit tag inheritance occurs when evaluating ABAC policies only. Tag inheritance doesn't apply generally.
