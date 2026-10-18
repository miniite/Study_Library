---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/sharing_over_oidc_u2m/01_Overview_of_the_user_to_machine_U2"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/sharing-over-oidc-u2m"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Open ID Connect (OIDC) federation in a U2M flow - Overview of the user-to-machine (U2M) authentication flow using OIDC token federation + Get the OIDC policy field values from Entra ID

[← overview](<_index.md>) · [Access the shared data using Power BI →](<02_Access_the_shared_data_using_Power.md>) · section 1/2 of [Read data shared using Open ID Connect (OIDC) federation in a U2M flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to use user-to-machine (U2M) OIDC federation to enable non-Databricks recipients to access Databricks-provided OpenSharing shares
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/sharing-over-oidc-u2m](https://learn.microsoft.com/en-us/azure/databricks/opensharing/sharing-over-oidc-u2m); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Overview of the user-to-machine (U2M) authentication flow using OIDC token federation

To use OIDC token federation for access to data shared by a Databricks provider, you do the following:

1. Give the Azure Databricks provider the IdP and user information that they request.
2. Use the OIDC profile generation portal URL that the provider sends you to access a profile file (Tableau) or OAuth sign-in page (Power BI).

If you, as a recipient, use Microsoft Entra ID as your Identity Provider, you can get the information requested by the provider by following these instructions. For other IdPs, refer to their documentation.

- **Issuer URL**: This is the token issuer, specified in the `iss` claim of OIDC JWT tokens.
  For Entra ID it is `https://login.microsoftonline.com/{tenantId}/v2.0`, replace `{tenantId}` with your Entra tenant ID. To learn how to find your tenant ID, see the [Microsoft Entra ID documentation](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-find-tenant).
- **Subject Claim**: Refers to the field in the JWT payload that identifies the entity (e.g., user or group) accessing the data. The specific field used depends on your Identity Provider (IdP) and your use case.
  For example, in Microsoft Entra ID, you might use the following values for U2M scenarios:

  - **`oid` (Object ID)**: Select when a single user requires access.
  - **`groups`**: Select when a group of users requires access.

  For other IdPs, refer to their documentation to determine the appropriate subject claim for your specific requirements.
- **Subject**: the Unique identifier of the identity which can access the shared data.

  - If you intend to share with a single user and choose `oid` for the subject claim, then you should find the Object ID of the user according to [Microsoft Entra ID documentation](https://learn.microsoft.com/en-us/partner-center/account-settings/find-ids-and-domain-names#find-the-user-object-id)
    and use that as subject.
  - If you choose groups as the subject-claim then you must find the group object Id
    Group object ID: In the Entra ID console, select groups, and search for the group. The object ID is displayed on the group row in the list. For groups claim, in the Entra Console, select groups, and find the object ID of your group.
- **Audience**: For U2M authentication, the recipient doesn't need this value. The Databricks provider always uses the following ID:

  `64978f70-f6a6-4204-a29e-87d74bfea138`

  This is the ID for the `Databricks published multi-tenant App(DeltaSharing)` OAuth-registered client app that recipients use to access Databricks shares using Power BI and Tableau.

### Example values for Entra ID

These are example configuration for sharing with a specific user with Object ID `11111111-2222-3333-4444-555555555555` in Entra ID tenant `aaaaaaaa-bbbb-4ccc-dddd-eeeeeeeeeeee`.

- Issuer: `https://login.microsoftonline.com/aaaaaaaa-bbbb-4ccc-dddd-eeeeeeeeeeee/v2.0`
- subject claim: `oid` (Object ID of a user)
- Subject: `11111111-2222-3333-4444-555555555555` [Microsoft Entra ID documentation](https://learn.microsoft.com/en-us/partner-center/account-settings/find-ids-and-domain-names#find-the-user-object-id)
- Audiences: `64978f70-f6a6-4204-a29e-87d74bfea138` (This is the client ID of the multi-tenant app registered by Databricks in Entra ID)

These are example configurations for sharing with a specific group with Object ID `66666666-2222-3333-4444-555555555555` in Entra ID tenant `aaaaaaaa-bbbb-4ccc-dddd-eeeeeeeeeeee`

- Issuer: `https://login.microsoftonline.com/aaaaaaaa-bbbb-4ccc-dddd-eeeeeeeeeeee/v2.0`
- subject claim: `groups`
- Subject: `66666666-2222-3333-4444-555555555555` (This is the object ID of the group, which can be found in the Entra ID console. You can select a group and find the object id of your group)
- Audiences: `64978f70-f6a6-4204-a29e-87d74bfea138` (This is the client ID of the multi-tenant app registered by Databricks in Entra ID)

Note

For U2M applications like Power BI and Tableau, the audience should be the multi-tenant app ID registered by Databricks in Entra ID, which is `64978f70-f6a6-4204-a29e-87d74bfea138`.

For more information about U2M applications and their OIDC Federation policies see [Read data shared using Open ID Connect (OIDC) federation in a U2M flow](<_index.md>).
