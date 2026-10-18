---
id: "TOOLS/Databricks/MS_Learn/25_Administration/readiness_report/01_About_divergences_Issues_the_repor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management readiness report - About divergences + Issues the report detects

[← overview](<_index.md>) · [Run the readiness report →](<02_Run_the_readiness_report.md>) · section 1/4 of [Automatic identity management readiness report](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Find external ID and group membership divergences between Azure Databricks and your identity provider with the automatic identity management readiness report.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## About divergences

Automatic identity management requires an identity-federated workspace. It uses an `externalId` to link Azure Databricks users and groups directly to your identity provider, specifically the object ID in Microsoft Entra ID or the user ID or group ID in Okta.

Missing or incorrect `externalId` values break metadata syncs and create duplicate identities. Because Azure Databricks group memberships are editable, they can also drift out of sync with your identity provider and cause complications if SCIM provisioning is turned off.

Note

The readiness report is only available to account admins.

The report helps you discover identities provisioned in Azure Databricks whose external IDs don't have a corresponding match in your identity provider. It also detects divergences between Azure Databricks and identity provider group memberships. The following examples show issues that the report helps you detect and resolve.

**Duplicate identities appear in the product**

When two identities with the same name but different sources appear in the Azure Databricks admin UIs, a misconfigured external ID is usually the cause. One account identity and one identity provider identity both appear in admin UIs and sharing dialogs.

To resolve this issue, fix the following error categories:

- `AIM_MISCONFIGURATION_CATEGORY_EXTERNAL_ID_NOT_IN_IDP`
- `AIM_MISCONFIGURATION_CATEGORY_EXTERNAL_ID_MATCH_NAME_MISMATCH`
- `AIM_MISCONFIGURATION_CATEGORY_NAME_MATCH_EXTERNAL_ID_MISMATCH`

**The group member count in the identity provider doesn't match the count in Azure Databricks**

The Azure Databricks UIs show the member count from the identity provider. The count excludes members that exist in the Azure Databricks group but not in the identity provider, even though those memberships still grant permissions.

To resolve this issue, fix the following error category:

- `AIM_MISCONFIGURATION_CATEGORY_GROUP_HAS_LOCAL_MEMBERS`

**Provisioning an identity provider group fails**

When you import an identity provider group, you might get an error that the group already exists in Azure Databricks. An existing account group usually reserves the name, because Azure Databricks enforces unique group names.

To resolve this issue, fix the following error category:

- `AIM_MISCONFIGURATION_CATEGORY_NAME_MATCH_EXTERNAL_ID_MISMATCH`

**A user or service principal display name in Azure Databricks doesn't match the identity provider**

A user's or service principal's unique name (the username for a user, or the application ID for a service principal) matches an identity provider identity, but its display name differs. Because automatic identity management matches on the unique name, the next sync overwrites the Azure Databricks display name with the value from your identity provider. This category applies to users and service principals only. Groups aren't checked for display name divergence.

To resolve this issue, fix the following error category:

- `AIM_MISCONFIGURATION_CATEGORY_NAME_MATCH_DISPLAY_NAME_MISMATCH`
