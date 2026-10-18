---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/08_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - BROWSE

[← Detailed Unity Catalog privileges reference - APPLY TAG](<07_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - CREATE CATALOG →](<09_Detailed_Unity_Catalog_privileges.md>) · section 8/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable object types: `CLEAN ROOM`, `EXTERNAL LOCATION`, `EXTERNAL METADATA`**
- **Applicable container objects: `CATALOG`**

The `BROWSE` privilege is a special privilege that allows users to discover and view metadata about objects without granting access to the underlying data. Users with `BROWSE` can:

- See that an object exists
- View its name, description, and tags
- Request access to it

For data objects (tables, views, volumes, and functions), `BROWSE` can be granted at the catalog level only. It allows you to discover and view all objects within that catalog, but it won't explicitly appear as an inherited privilege when viewing permissions on schemas and child objects in Catalog Explorer.

For [external locations](<../securable_objects/13_External_location.md#external-location>), [external metadata](<../securable_objects/13_External_location.md#external-metadata>), and [clean rooms](<../securable_objects/15_Connection.md#clean-room>), you can grant `BROWSE` directly on the object itself.

Users with `BROWSE` do not need usage privileges like `USE CATALOG` or `USE SCHEMA` to discover and view metadata.

Databricks recommends granting `BROWSE` on [catalogs](<../securable_objects/03_Catalog.md#catalog>) to the `All account users` group to make data discoverable throughout your organization. This enables users to find data and request access without requiring administrators to grant permissions preemptively.
