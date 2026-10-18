---
id: "TOOLS/Databricks/MS_Learn/25_Administration/automatic_identity_management/02_Automatic_identity_management_vs_S"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management - Automatic identity management vs SCIM provisioning

[← User, service principal, and group statuses](<01_User_service_principal_and_group_s.md>) · [Azure Databricks external ID and Microsoft Entra ID object ID →](<03_Azure_Databricks_external_ID_and_M.md>) · section 2/10 of [Automatic identity management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn how Azure Databricks automatically syncs users, service principals, and groups from your identity provider without SCIM provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When automatic identity management is enabled, all users, groups, and group memberships sync from your identity provider to Azure Databricks so SCIM provisioning is not necessary. If you keep SCIM provisioning running in parallel, SCIM continues to manage identities that were added using SCIM provisioning. It does not manage identities that were not added using SCIM provisioning.

SCIM provisioning requires the Cloud Application Administrator role and a separate Microsoft Entra ID application.

Azure Databricks recommends using automatic identity management. The table below compares features of automatic identity management with the features of SCIM provisioning.

| Features | Automatic identity management | SCIM provisioning |
| --- | --- | --- |
| Sync users | ✓ | ✓ |
| Sync groups | ✓ | ✓ (Direct members only) |
| Sync nested groups | ✓ |  |
| Sync service principals | ✓ |  |
| Available by default within Azure Databricks | ✓ |  |
| Works with all Microsoft Entra ID editions | ✓ |  |
| Available without Microsoft Entra ID admin roles | ✓ |  |
| Requires identity federation | ✓ |  |
