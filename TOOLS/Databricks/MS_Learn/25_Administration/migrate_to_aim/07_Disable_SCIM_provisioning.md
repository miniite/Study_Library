---
id: "TOOLS/Databricks/MS_Learn/25_Administration/migrate_to_aim/07_Disable_SCIM_provisioning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to automatic identity management with Microsoft Entra ID - Disable SCIM provisioning

[← Disable automatic identity management](<06_Disable_automatic_identity_managem.md>) · [Migration considerations →](<08_Migration_considerations.md>) · section 7/8 of [Migrate to automatic identity management with Microsoft Entra ID](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to migrate your Databricks account from SCIM provisioning to automatic identity management with Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After validating automatic identity management, you can optionally disable SCIM provisioning. Disable SCIM only after confirming that all of the following conditions are met in your environment:

- **No nested groups**: Your identity structure does not rely on nested group memberships in Microsoft Entra ID.
- **External ID alignment**: Groups were replicated from Microsoft Entra ID using the SCIM Connector app, so `externalId` values in Azure Databricks match the corresponding Microsoft Entra ID `objectId` values. Run the [Automatic identity management readiness report](<../readiness_report/_index.md>) to identify any mismatches.
- **No local membership modifications**: Group memberships have been managed only through SCIM and have not been manually modified in Azure Databricks. The readiness report can detect locally modified memberships.

If your environment does not meet all of these conditions, Databricks recommends continuing to run SCIM provisioning and automatic identity management in parallel.

### Known limitations after disabling SCIM

**Persistent SCIM-synced group memberships**

Group memberships that were synced by SCIM persist after SCIM is disabled. For example, if a child group C is nested under parent group P in Microsoft Entra ID, and the C to P relationship is later removed in Microsoft Entra ID, the user may still inherit permissions from P because the membership remains in Azure Databricks. Databricks recommends cleaning up direct group memberships from external groups before disabling SCIM.

**Environments with nested group structures**

For environments that use nested group structures, Databricks recommends continuing to run SCIM provisioning alongside automatic identity management to keep nested group memberships in sync.

**Manually modified group memberships**

If group memberships have been manually edited in Azure Databricks, those memberships are not synchronized with Microsoft Entra ID after you disable SCIM and may become stale over time. When automatic identity management is enabled, Microsoft Entra ID is the source of truth for group memberships, so Databricks recommends removing any locally modified memberships. Run the [Automatic identity management readiness report](<../readiness_report/_index.md>) to identify these memberships before disabling SCIM.
