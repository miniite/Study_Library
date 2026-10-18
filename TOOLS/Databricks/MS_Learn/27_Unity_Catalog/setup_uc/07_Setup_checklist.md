---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/setup_uc/07_Setup_checklist"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog setup guide - Setup checklist

[← Step 5: Grant privileges to users](<06_Step_5_Grant_privileges_to_users.md>) · [Next steps →](<08_Next_steps.md>) · section 7/8 of [Unity Catalog setup guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to set up Unity Catalog in a new Azure Databricks workspace. Configure admin roles, users, compute, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you've completed all five steps, Unity Catalog is set up in your workspace and your users can start working with data. Use the following checklist to confirm everything is in place:

- [ ] Unity Catalog is enabled, meaning a Unity Catalog metastore is attached to your workspace. See [Step 1: Confirm that your workspace is enabled for Unity Catalog](#confirm-uc).
- [ ] Users are added to the workspace and have appropriate roles. See [Step 2: Manage workspace access and identities](#manage-identities).
- [ ] Unity Catalog-compliant compute is available. See [Step 3: Create Unity Catalog-compliant compute](#create-compute).
- [ ] Catalogs and schemas are created to organize your data. See [Step 4: Create catalogs and schemas](#create-catalogs).
- [ ] Users can access the intended catalogs. See [Step 5: Grant privileges to users](#grant-privileges).
