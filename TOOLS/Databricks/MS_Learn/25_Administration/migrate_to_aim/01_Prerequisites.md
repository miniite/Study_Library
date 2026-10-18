---
id: "TOOLS/Databricks/MS_Learn/25_Administration/migrate_to_aim/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to automatic identity management with Microsoft Entra ID - Prerequisites

[← overview](<_index.md>) · [What stays the same →](<02_What_stays_the_same.md>) · section 1/8 of [Migrate to automatic identity management with Microsoft Entra ID](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to migrate your Databricks account from SCIM provisioning to automatic identity management with Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before enabling automatic identity management, confirm that your environment meets the following requirements:

- **Premium or Enterprise tier**: Automatic identity management is not available on Standard tier accounts. To check your tier, go to **Account console > Account settings > Subscription tier**.
- **Single Microsoft Entra ID tenant**: Automatic identity management does not support cross-tenant identities. All users, groups, and service principals must belong to a single Microsoft Entra ID tenant. Environments with cross-tenant identities must remain on SCIM provisioning.
- **Identity federation enabled on at least one workspace**: Automatic identity management requires at least one identity-federated workspace. Non-federated workspaces continue to function but do not use automatic identity management. To check, open **Workspaces** in the account console and look for the **Identity federation** badge. To enable it, see [Enable identity federation](<../users_groups/_index.md>).
- **Account admin role**: Only account admins can enable automatic identity management. To check your role, go to **Account console > User Management** and confirm that your role chip shows **Account admin**.
