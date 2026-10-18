---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/39_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - MANAGE ALLOWLIST

[← Detailed Unity Catalog privileges reference - MANAGE ACCESS CONTROL](<38_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - MODIFY →](<40_Detailed_Unity_Catalog_privileges.md>) · section 39/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 39/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable container objects: Unity Catalog metastore**

Allows a user to add, modify, and remove entries in the allowlist that controls which init scripts, JAR files, and Maven coordinates can run on Unity Catalog-enabled clusters configured with standard access mode. By default, the allowlist is empty.

Because users with `MANAGE ALLOWLIST` can control what code runs on standard access mode compute, Databricks recommends granting this privilege to metastore admins and trusted platform administrators only.

See [Allowlist libraries and init scripts on compute with standard access mode (formerly shared access mode)](<../../18_Compute/allowlist.md>).
