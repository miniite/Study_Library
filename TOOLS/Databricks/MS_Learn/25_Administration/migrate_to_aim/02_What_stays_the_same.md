---
id: "TOOLS/Databricks/MS_Learn/25_Administration/migrate_to_aim/02_What_stays_the_same"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to automatic identity management with Microsoft Entra ID - What stays the same

[← Prerequisites](<01_Prerequisites.md>) · [Migrate without existing SCIM provisioning →](<03_Migrate_without_existing_SCIM_prov.md>) · section 2/8 of [Migrate to automatic identity management with Microsoft Entra ID](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to migrate your Databricks account from SCIM provisioning to automatic identity management with Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you enable automatic identity management, the following are preserved:

- **SCIM-synced group memberships**: Automatic identity management does not remove group memberships that were originally synced by SCIM. This is by design to avoid breaking jobs and permissions that depend on those memberships.
- **Existing permissions**: Workspace and Unity Catalog permissions continue to resolve against the same principals.
- **Active sessions**: Automatic identity management does not force user logouts or interrupt running sessions.
- **Running jobs**: Service principals authenticated with current credentials continue to work.
- **Workspace-local groups**: Automatic identity management only manages account-level identities. Workspace-local groups continue to work but are not synced from Microsoft Entra ID.
- **Databricks-only service principals**: Service principals not registered in Microsoft Entra ID are unaffected.
