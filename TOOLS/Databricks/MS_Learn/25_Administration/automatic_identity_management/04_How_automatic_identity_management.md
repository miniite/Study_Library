---
id: "TOOLS/Databricks/MS_Learn/25_Administration/automatic_identity_management/04_How_automatic_identity_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management - How automatic identity management matches identities

[← Azure Databricks external ID and Microsoft Entra ID object ID](<03_Azure_Databricks_external_ID_and_M.md>) · [How group membership sync works →](<05_How_group_membership_sync_works.md>) · section 4/10 of [Automatic identity management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn how Azure Databricks automatically syncs users, service principals, and groups from your identity provider without SCIM provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When automatic identity management syncs an identity, it matches that identity to the correct user, service principal, or group in your identity provider. The information Azure Databricks uses to find the match depends on how the sync is triggered.

### Matching during sign-in

When a user signs in through single sign-on, Azure Databricks receives a token from your identity provider, reads the username from the token, and matches the signing-in user to a Azure Databricks account user by that username.

The Microsoft Entra ID sign-in token also includes the user's object ID and tenant ID. Azure Databricks records the object ID on the account user as its `externalId` and uses it as the authoritative link when a sync is keyed on the external ID, such as the [external identities API](https://docs.databricks.com/api/iam/v2/account-external-user) or adding a user from the account console. At sign-in, though, it's the username in the token that resolves the user.

### Matching by username

Some flows identify the user by the Azure Databricks username instead of the external ID, such as creating or refreshing a permission context or personal access token authentication. These flows carry no Microsoft Entra ID token, or a token without full data. Azure Databricks searches Microsoft Entra ID for a user whose user principal name (UPN) or email equals the Azure Databricks username, and prefers a UPN match over an email match. It then updates the account user with the external IDs from the matched identity.

For example, if a Azure Databricks user has the username `alice@contoso.com`, Azure Databricks first looks for an Microsoft Entra ID user with the UPN `alice@contoso.com`. If no UPN matches, it looks for a user whose email is `alice@contoso.com`.

### Matching when resolving and creating users

When you share an object with an Microsoft Entra ID identity that isn't in Azure Databricks yet, or when the [external user](https://docs.databricks.com/api/iam/v2/account-external-user) API is called, Azure Databricks matches an existing Azure Databricks user by its external ID. If no user matches, Azure Databricks creates one just-in-time and sets the username based on how the user exists in Microsoft Entra ID:

- Users created in your tenant: Azure Databricks uses the UPN as the username. For example, an Microsoft Entra ID user with the UPN `bob@contoso.com` becomes a Azure Databricks user with the username `bob@contoso.com`.
- Users invited or synced through B2B collaboration (guests): Azure Databricks prefers the email as the username, and falls back to the UPN when the guest object has no email. For example, a guest whose UPN is `carol_fabrikam.com#EXT#@contoso.onmicrosoft.com` and whose email is `carol@fabrikam.com` becomes a Azure Databricks user with the username `carol@fabrikam.com`.

### Cases that automatic identity management can't resolve

Some identity provider configurations prevent Azure Databricks from reliably matching the intended user. Set up your identities to avoid the following cases.

**Multiple users match the same email**

If more than one Microsoft Entra ID user has an email that equals the Azure Databricks username, and none of them has a matching UPN, Azure Databricks can't determine which user you intend. It matches one of them with no guaranteed order, so it might sync the wrong user, and syncs can flip between the matched users over time.

For example, a Azure Databricks user has the username `dana@contoso.com`. In Microsoft Entra ID, two users have the email `dana@contoso.com`: a member account whose UPN is `d.lee@fabrikam.com`, and a guest account whose UPN is `dana_contoso.com#EXT#@fabrikam.onmicrosoft.com`. The username matches the email on both users, but matches neither UPN, so Azure Databricks can't tell them apart and matches one of them arbitrarily.

To avoid this case, make sure the intended Microsoft Entra ID user's UPN equals the Azure Databricks username, and don't keep multiple Microsoft Entra ID objects that share an email.

**The username comes from a different tenant**

A guest user can sign in with a token that carries a username from their home tenant, while the guest object in your tenant has neither a UPN nor an email that equals that username. At sign-in this still works, because the token carries that home-tenant username and Azure Databricks matches the account user by it. A flow that matches on the Azure Databricks username, such as a session refresh, then searches Microsoft Entra ID for a user whose UPN or email equals the username and can't find the guest object to sync. A flow that matches on the external ID, such as resolving or sharing through the [external identities API](https://docs.databricks.com/api/iam/v2/account-external-user) or the account console, can instead create a second Azure Databricks user that shares the guest's external ID, which you should avoid.

For example, a Azure Databricks user has the username `erin@fabrikam.com`, carried from the user's home tenant. In your tenant, the guest object has the UPN `erin_fabrikam.com#EXT#@contoso.onmicrosoft.com` and no matching email. At sign-in, the token's username equals `erin@fabrikam.com`, so Azure Databricks matches the user by username. But in a flow without a token, Azure Databricks searches for a UPN or email equal to `erin@fabrikam.com` and finds no user.

To avoid this case, make sure the guest object's email equals the Azure Databricks username, and that this email is unique within the tenant so it doesn't collide with another Microsoft Entra ID object.
