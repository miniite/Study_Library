---
id: "TOOLS/Databricks/MS_Learn/25_Administration/account_access_denylist"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/account-access-denylist"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deny identities access to your account

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/account-access-denylist)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the account access denylist to control which identities from your identity provider can access your Databricks account when automatic identity management is enabled.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/account-access-denylist](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/account-access-denylist); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When automatic identity management is enabled, you can configure the account access denylist to control which identities from Microsoft Entra ID are allowed to access your Azure Databricks account. Using a denylist model, account admins add specific users, groups, or service principals to the denylist to block their access.

Denylist membership is transitive. If you deny a group, all members of that group are also denied, including users who belong through nested group membership. Denied users and service principals are automatically set to **Inactive** in the Azure Databricks account.

Note

The denylist blocks access. To control which groups are discoverable in search and pickers without blocking access, use group visibility filters instead. See [Control which groups are visible in your account](<group_visibility_filters.md>).

## Configure the account access denylist

Account admins can configure the account access denylist in the account console. The denylist is an account-level configuration and applies across all workspaces in your account.

Each account supports a maximum of 100 rules.

1. As an account admin, log in to the account console.
2. In the sidebar, click **Security**.
3. Click the **Identity provider setup** tab, then in the **Identity management** section click **Automatic identity management**.
4. Click the option to edit identities in Microsoft Entra ID.
5. Search for users, service principals, or groups from Microsoft Entra ID to add to the denylist.
6. Save your changes.

Deny rules are inherited. If a parent group is denied, all members of its child groups are also denied access. Changes to the denylist can take up to 10 minutes to take effect.

## Test the denylist

The account access denylist includes a test mode. Use it to verify whether a specific user, service principal, or group would be denied access based on your current denylist configuration before you apply it.

1. In the denylist configuration, click **Test mode**.
2. Search for the user, service principal, or group you want to test.
3. Review the result to see whether the identity would be denied access.

## How deny rules work

When an identity is added to the denylist, the following effects apply:

**Denied identities cannot log in to Azure Databricks**

- Denied users and service principals cannot log in to Azure Databricks or use their personal access tokens.
- If a group is denied, all members and transitive members of that group are also denied.
- If a denied identity attempts to log in, the system might still provision it in the account, but sets it to an inactive state even if it is active in Microsoft Entra ID.
- IAMv2 APIs (such as the [external user](https://docs.databricks.com/api/iam/v2/account-external-user), [external group](https://docs.databricks.com/api/iam/v2/account-external-group), and [external service principal](https://docs.databricks.com/api/iam/v2/account-external-service-principal) APIs) also provision denied principals as inactive.

Note

When evaluating deny rules, local group membership overrides take precedence over external identity provider groups. For example, if you manually add a user to a group using the Azure Databricks API and create a deny rule for that group, the user is denied regardless of their status in Microsoft Entra ID.

**Denied identities do not appear in sharing dialogs or identity selectors**

- Denied principals are filtered out from user-facing identity selection experiences, such as sharing dialogs.
- If a denied principal already has permissions, those permissions remain visible.
- Denied principals cannot log in, so they cannot use any granted permissions.
- APIs can still grant permissions to denied principals, but those permissions are not usable.

**Denied identities are visible to admins with a denied status**

- Denied principals remain visible in the account administrator and workspace administrator pages.
- Their status is shown as **Denied**.

**Denied identities cannot be deleted without first being removed from the denylist**

- users, service principals, and groups in the denylist cannot be deleted from the account until they are removed from the denylist.

**Group external IDs cannot be updated for denied groups**

- Groups in the denylist cannot have their `externalId` updated until they are removed from the denylist.
