---
id: "TOOLS/Databricks/MS_Learn/25_Administration/automatic_identity_management/03_Azure_Databricks_external_ID_and_M"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management - Azure Databricks external ID and Microsoft Entra ID object ID

[← Automatic identity management vs SCIM provisioning](<02_Automatic_identity_management_vs_S.md>) · [How automatic identity management matches identities →](<04_How_automatic_identity_management.md>) · section 3/10 of [Automatic identity management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how Azure Databricks automatically syncs users, service principals, and groups from your identity provider without SCIM provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks uses the Microsoft Entra ID `ObjectId` as the authoritative link for syncing identities and group memberships, and automatically updates the `externalId` field to match the `ObjectId` in a daily recurring flow. Databricks recommends against mixing provisioning methods. Adding the same identity through both automatic identity management and SCIM provisioning causes duplicate entries and permission conflicts. Use automatic identity management as the single source of truth, with group memberships mirroring Microsoft Entra ID.

You can merge these duplicate identities by providing their external ID in Azure Databricks. Use the [Account Users](https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1), [Account Service Principals](https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1), or [Account Groups](https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1) API to update the principal to add their Microsoft Entra ID `objectId` in the `externalId` field. To find principals whose `externalId` doesn't match Microsoft Entra ID, run the [Automatic identity management readiness report](<../readiness_report/_index.md>).

Because the `externalId` can update over time, Azure Databricks strongly recommends that you don't use custom workflows that depend on the `externalId` field.
