---
id: "TOOLS/Databricks/MS_Learn/25_Administration/migrate_to_aim/03_Migrate_without_existing_SCIM_prov"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to automatic identity management with Microsoft Entra ID - Migrate without existing SCIM provisioning

[← What stays the same](<02_What_stays_the_same.md>) · [Migrate from existing SCIM provisioning →](<04_Migrate_from_existing_SCIM_provisi.md>) · section 3/8 of [Migrate to automatic identity management with Microsoft Entra ID](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to migrate your Databricks account from SCIM provisioning to automatic identity management with Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this path if your Azure Databricks account has no account-level SCIM provisioning. This is the simplest migration path.

1. Audit automations that reference service principals by display name.

   When automatic identity management is enabled, Azure Databricks treats Microsoft Entra ID as the authoritative source and overwrites custom service principal display names with those from Microsoft Entra ID. To prevent broken workflows, update any automation (such as Terraform configurations or scripts) to reference service principals by their application ID instead of display name.
2. Enable automatic identity management:

   1. As an account admin, log in to the account console.
   2. Click **Security**.
   3. On the **Identity provider setup** tab, under **Identity management**, toggle **Automatic identity management** to **Enabled**.
   4. Allow 5 to 10 minutes for the change to propagate.
3. (Optional) Configure the account access denylist. Use the account access denylist to restrict specific Microsoft Entra ID identities from accessing your Azure Databricks account. See [Deny identities access to your account](<../account_access_denylist.md>).
4. (Optional) Notify workspace admins. Share the [automatic identity management overview](<../automatic_identity_management/_index.md>) with workspace admins so they understand the expected behavior changes, including just-in-time provisioning.

After enabling automatic identity management, complete the [validation steps](#validate).
