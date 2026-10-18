---
id: "TOOLS/Databricks/MS_Learn/25_Administration/automatic_identity_management/07_Enable_automatic_identity_manageme"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management - Enable automatic identity management

[← Nested groups and service principals](<06_Nested_groups_and_service_principa.md>) · [Disable automatic identity management →](<08_Disable_automatic_identity_managem.md>) · section 7/10 of [Automatic identity management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn how Azure Databricks automatically syncs users, service principals, and groups from your identity provider without SCIM provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Automatic identity management is enabled by default for accounts created after August 1, 2025. Account admins can enable automatic identity management in the account console.

1. As an account admin, log in to the account console.
2. In the sidebar, click **Security**.
3. In the **Identity provider setup** tab, under **Identity management**, toggle **Automatic identity management** to **Enabled**.

   Changes take five to ten minutes to take effect.

![Enabled automatic identity management in the account.](<../../_media/enable_aim_93ee15_16d2b4.png>)

After your account is enabled, to add and remove users, service principals, and groups from your identity provider, follow the instructions below:

- [Add users to your account](<../users/_index.md>)
- [Add service principals to your account](<../manage_service_principals/_index.md>)
- [Add groups to your account](<../manage_groups/_index.md>)

To migrate from SCIM provisioning, see [Migrate to automatic identity management with Microsoft Entra ID](<../migrate_to_aim/_index.md>).
