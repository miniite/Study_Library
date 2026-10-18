---
id: "TOOLS/Databricks/MS_Learn/25_Administration/readiness_report/04_Error_categories_and_remediation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management readiness report - Error categories and remediation

[← Interpret the report output](<03_Interpret_the_report_output.md>) · [overview ↑](<_index.md>) · section 4/4 of [Automatic identity management readiness report](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Find external ID and group membership divergences between Azure Databricks and your identity provider with the automatic identity management readiness report.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/readiness-report); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The report groups issues into the error categories below. Each category explains what the error means and how to resolve it. Fix each affected principal using the resolution for its category.

`AIM_MISCONFIGURATION_CATEGORY_EXTERNAL_ID_NOT_IN_IDP`

The provisioned identity has an external ID set, but it doesn't match any identity of the same type in the identity provider. The `externalId` is misconfigured.

To resolve:

1. Update the `externalId` to a valid value, or remove it. If you set a new `externalId`, make sure no other identity uses it. See [Update the external ID for a principal](#update-external-id) or [Remove the external ID for a group](#remove-external-id).
2. To determine which `externalId` to use, see the `AIM_MISCONFIGURATION_CATEGORY_NAME_MATCH_EXTERNAL_ID_MISMATCH` category.

**If unresolved**: If the `externalId` should link to an identity provider identity, you might see duplicate identities: one with an incorrect `externalId` and one from the identity provider.

`AIM_MISCONFIGURATION_CATEGORY_EXTERNAL_ID_MATCH_NAME_MISMATCH`

The Azure Databricks identity has an external ID that maps to an identity with a different unique name in the identity provider.

To resolve:

- **Users and service principals**: Update the Azure Databricks username. File a support ticket to request the change.
- **Groups**: Check whether any account groups reserve the group name (Azure Databricks enforces unique group names). If so, rename the account group so the external group can claim the name.

**If unresolved**: When users log in, this frequently creates a second user with the same `externalId` but a different username. For groups, the external group often can't sync its name with its identity provider counterpart.

`AIM_MISCONFIGURATION_CATEGORY_NAME_MATCH_EXTERNAL_ID_MISMATCH`

The Azure Databricks identity has a unique name match with an identity provider identity, but its `externalId` doesn't match.

To resolve, in most cases, update the Azure Databricks `externalId` to match the identity provider identity. Confirm this is correct for your setup, because it can vary based on your identity provider and local data. Use the `idpPrincipalExternalId` field to find the `externalId` to use, then follow [Update the external ID for a principal](#update-external-id).

**If unresolved**: You might see duplicate identities: one with an incorrect or missing `externalId` and one from the identity provider. Provisioning an identity provider group with the same name might also fail, because an account group already uses the name (Azure Databricks enforces unique group names).

`AIM_MISCONFIGURATION_CATEGORY_NAME_MATCH_DISPLAY_NAME_MISMATCH`

A Azure Databricks user or service principal has a unique name match with an identity provider identity, but its display name differs. The unique name is the username for a user, or the application ID for a service principal. Because automatic identity management matches on the unique name, it treats the identity provider display name as the source of truth. This category applies to users and service principals only. Groups aren't checked for display name divergence.

To resolve, confirm the display name in your identity provider is correct. If you want to keep the Azure Databricks display name, update the user or service principal in your identity provider before the next sync.

**If unresolved**: The next sync overwrites the Azure Databricks display name with the identity provider value. This is disruptive if you rely on the display name, for example in automations that reference it.

`AIM_MISCONFIGURATION_CATEGORY_GROUP_HAS_LOCAL_MEMBERS`

The Azure Databricks group has members, with or without an `externalId`, that have no corresponding membership in the identity provider.

To resolve, make the identity provider the source of truth: Databricks recommends removing locally added members from the group using SCIM. If a member belongs in the group, create the member in the identity provider and add it to the identity provider group. See the `localMembersWithExternalId` and `localMembersWithoutExternalId` fields in the output for the affected members.

**If unresolved**: Members inherit permissions from the identity provider group but don't appear in the identity provider, which makes auditing permissions difficult. Member counts in the UI reflect only identity provider members, so they exclude these members.

## Update the external ID for a principal

To update the `externalId`, use the Account SCIM API. For the full request format, see [Account SCIM v2.1 API reference](https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1).

Tip

Log the API calls that you make so that you can roll back changes if any problems come up during the process.

Send a `PATCH` request to the endpoint for the principal type:

```text
PATCH https://<account-console-url>/api/2.1/accounts/<account-id>/scim/v2/<Users|Groups|ServicePrincipals>/<databricks-id>
```

```json
{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
  "Operations": [
    {
      "op": "replace",
      "path": "externalId",
      "value": "<new-external-id>"
    }
  ]
}
```

## Remove the external ID for a group

To remove the `externalId` for a group, use the Account SCIM API. Set the value to an empty string.

Note

Azure Databricks currently supports this operation for groups only.

```text
PATCH https://<account-console-url>/api/2.1/accounts/<account-id>/scim/v2/Groups/<databricks-id>
```

```json
{
  "schemas": ["urn:ietf:params:scim:api:messages:2.0:PatchOp"],
  "Operations": [
    {
      "op": "replace",
      "path": "externalId",
      "value": ""
    }
  ]
}
```

## Additional resources

| Resource | Description |
| --- | --- |
| [Automatic identity management](<../automatic_identity_management/_index.md>) | Overview of automatic identity management and how it syncs identities without SCIM. |
| [Migrate to automatic identity management with Microsoft Entra ID](<../migrate_to_aim/_index.md>) | Migrate an existing account to automatic identity management. |
