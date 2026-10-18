---
id: "TOOLS/Databricks/MS_Learn/25_Administration/migrate_to_aim/04_Migrate_from_existing_SCIM_provisi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to automatic identity management with Microsoft Entra ID - Migrate from existing SCIM provisioning

[← Migrate without existing SCIM provisioning](<03_Migrate_without_existing_SCIM_prov.md>) · [Validate automatic identity management →](<05_Validate_automatic_identity_manage.md>) · section 4/8 of [Migrate to automatic identity management with Microsoft Entra ID](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to migrate your Databricks account from SCIM provisioning to automatic identity management with Microsoft Entra ID.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this path if your Azure Databricks account currently uses account-level SCIM provisioning. Databricks recommends enabling automatic identity management alongside your existing SCIM provisioning and running both in parallel. You can disable SCIM after validating that automatic identity management is working correctly.

### What changes when you enable automatic identity management

| Behavior | Before automatic identity management | After automatic identity management |
| --- | --- | --- |
| Identity origin | SCIM pushes users, groups, and service principals from Microsoft Entra ID to the account SCIM endpoint on a schedule. | Azure Databricks reads identities directly from Microsoft Entra ID using the Graph API. Provisioning is just-in-time (JIT) on first use or login. |
| Group memberships | Direct members only. Nested groups must be flattened in Microsoft Entra ID or in SCIM scope rules. | Transitive group memberships are expanded automatically. |
| Group membership sync latency | Wait for the next SCIM cycle, typically 40 minutes. | Browser sign-in: up to 5 minutes. Non-browser (jobs, CLI, service principals): up to 40 minutes. |
| Service principal provisioning | Service principals are pushed by SCIM scope rules. | Service principals are provisioned on first authenticated use. No SCIM push is required. |
| Group renames in Microsoft Entra ID | SCIM updates the display name on the next sync cycle. | Group names are not proactively re-synced. An account admin opening the group detail page in the account console triggers a refresh. You can also read the group with the [external group API](https://docs.databricks.com/api/iam/v2/account-external-group), which resolves it against Microsoft Entra ID and refreshes it in Azure Databricks. |

### Prepare for migration

1. Run the [Automatic identity management readiness report](<../readiness_report/_index.md>).

   The readiness report identifies and helps you resolve external ID and group membership mismatches between Azure Databricks and Microsoft Entra ID, and identifies which workspaces are identity-federated.

   Note

   Automatic identity management uses the Microsoft Entra ID `objectId` as the authoritative link for syncing identities. If a principal's `externalId` in Azure Databricks does not match its Microsoft Entra ID `objectId`, identities can appear multiple times in the product and external ID-based sync can fail. Run the readiness report before enabling automatic identity management to identify and resolve these misconfigurations. For the full list of misconfigurations and their impact, see [Error categories and remediation](<../readiness_report/_index.md>).
2. Audit automations that reference service principals by display name.

   When automatic identity management is enabled, Azure Databricks treats Microsoft Entra ID as the authoritative source and overwrites custom service principal display names with those from Microsoft Entra ID. To prevent broken workflows, update any automation (such as Terraform configurations or scripts) to reference service principals by their application ID instead of display name.
3. (Optional) Configure the account access denylist. See [Deny identities access to your account](<../account_access_denylist.md>).
4. (Optional) Notify workspace admins. Share the [automatic identity management overview](<../automatic_identity_management/_index.md>) with workspace admins so they understand the expected behavior changes, including just-in-time provisioning.

### Enable automatic identity management

1. As an account admin, log in to the account console.
2. Click **Security**.
3. On the **Identity provider setup** tab, under **Identity management**, toggle **Automatic identity management** to **Enabled**.
4. Allow 5 to 10 minutes for the change to propagate.

Automatic identity management and SCIM provisioning run in parallel while both are active. SCIM continues to manage identities that it originally provisioned. After you validate automatic identity management, you can disable SCIM. See [Disable SCIM provisioning](#disable-scim).
