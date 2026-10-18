---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_groups/10_Manage_groups_using_the_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage groups - Manage groups using the API

[← Remove groups from your Azure Databricks account](<09_Remove_groups_from_your_Azure_Data.md>) · [overview ↑](<_index.md>) · section 10/10 of [Manage groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn how admins create and manage Azure Databricks groups. Groups make it easier to assign access to workspaces, data, and other securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins and workspace admins and group managers can add, delete, and manage groups in the Azure Databricks account using the Account Groups API. Account admins and workspace admins and group managers must invoke the API using a different endpoint URL:

- Account admins use `{account-domain}/api/2.1/accounts/{account_id}/scim/v2/`.
- Workspace admins and group managers use `{workspace-domain}/api/2.0/account/scim/v2/`.

For details, see the [Account Groups API](https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1).

Account and workspace admins can use the Workspace Assignment API to assign groups to workspaces. The Workspace Assignment API is supported through the Azure Databricks account and workspaces.

- Account admins use `{account-domain}/api/2.0/accounts/{account_id}/workspaces/{workspace_id}/permissionassignments`.
- Workspace admins use `{workspace-domain}/api/2.0/preview/permissionassignments/principals/{group_id}`.

See [Workspace Assignment API](https://docs.databricks.com/api/account/workspaceassignment).

### Manage permissions for a group using the API

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Group managers can manage group permissions using the Accounts Access Control API. Account admins, workspace admins, and group managers must invoke the API using a different endpoint URL:

- Account admins use `{account-domain}/api/2.0/preview/accounts/{account_id}/access-control/assignable-roles`.
- Workspace admins and group managers use `{workspace-domain}/api/2.0/preview/accounts/access-control/assignable-roles`.

See [Account Access Control API](https://docs.databricks.com/api/account/accountaccesscontrol) and [Accounts Access Control Workspace Proxy API](https://docs.databricks.com/api/workspace/accountaccesscontrolproxy).

#### Grant or revoke the Assume permission on a group

Use the [Account Access Control API](https://docs.databricks.com/api/account/accountaccesscontrol) to retrieve the current rule set for the group and then update it with the **Assume** permission.

The rule set operations are available at two equivalent endpoints. Select the one that matches where your code runs:

- **From a workspace URL**: `{workspace-url}/api/2.0/preview/accounts/access-control/rule-sets`. The account ID is inferred from the workspace context. Authenticate with a workspace OAuth token.
- **From the account URL**: `{account-domain}/api/2.0/preview/accounts/{account-id}/access-control/rule-sets`. Use this form for automation that runs outside a workspace context, such as account-level scripts or CI pipelines. Authenticate with an account OAuth token.

The `name` field in the request body is the same in both cases: `accounts/{account-id}/groups/{group-id}/ruleSets/default`. The following examples use the workspace URL form.

First, get the current rule set. Save the `etag` value from the response, because you must include it in the PUT request.

```bash
curl --request GET \
  --location '{workspace-url}/api/2.0/preview/accounts/access-control/rule-sets' \
  --header 'Authorization: Bearer $OAUTH_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "accounts/{account-id}/groups/{group-id}/ruleSets/default",
    "etag": ""
  }'
```

Then, update the rule set to grant the `roles/group.assumer` role.

Important

This is a PUT operation that replaces the entire rule set. Always include the existing `roles/group.manager` grants returned by the GET request to avoid removing existing Manage permissions.

```bash
curl --request PUT \
  --location '{workspace-url}/api/2.0/preview/accounts/access-control/rule-sets' \
  --header 'Authorization: Bearer $OAUTH_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "accounts/{account-id}/groups/{group-id}/ruleSets/default",
    "rule_set": {
      "name": "accounts/{account-id}/groups/{group-id}/ruleSets/default",
      "grant_rules": [
        {
          "role": "roles/group.assumer",
          "principals": [
            "users/{user-name}",
            "groups/{group-name}",
            "servicePrincipals/{application-id}"
          ]
        },
        {
          "role": "roles/group.manager",
          "principals": [
            "users/{manager-user-name}"
          ]
        }
      ],
      "etag": "{etag-from-get-response}"
    }
  }'
```

Replace the `principals` arrays with the identities you want to grant each role. Use the format `users/{user-name}`, `groups/{group-name}`, or `servicePrincipals/{application-id}`.

To revoke the Assume permission, submit a PUT request with an updated `grant_rules` array that omits the identity you want to remove.

### API examples for managing groups

The following examples show how workspace admins can use the [Account Groups API](https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1) and the [Workspace Assignment API](https://docs.databricks.com/api/account/workspaceassignment) to manage groups. Workspace admins authenticate to their workspace using an API token.

#### Create an account group

```bash
curl --request POST \
  --location '{workspace-domain}/api/2.0/account/scim/v2/Groups' \
  --header 'Authorization: Bearer $OAUTH_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
    "displayName": "<group-name>"
  }'
```

This returns a group ID for the new account group. Save it for reference in the following API examples.

### Add a group to your workspace

The following example adds a group to your workspace with workspace user permissions. You can also set `permissions` to [“ADMIN”] to grant the group the workspace admin role.

```bash
curl --location --request PUT '{workspace-domain}/api/2.0/preview/permissionassignments/principals/{group-id}' \
  --header 'Authorization: Bearer $OAUTH_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
    "permissions": ["USER"]
  }'
```

### Remove a group from your workspace

The following example removes a group from your workspace. Removing a group from your workspace does not delete the group from the account.

Note

You cannot remove groups that are indirectly assigned to the workspace through membership in another group. To remove these groups, you must either remove them from their parent group or remove them at the account level.

```bash
curl --location --request PUT '{workspace-domain}/api/2.0/preview/permissionassignments/principals/{group-id}' \
  --header 'Authorization: Bearer $OAUTH_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
    "permissions": []
  }'
```

### Add a member to a group

```bash
curl --location --request PATCH '{workspace-domain}/api/2.0/account/scim/v2/Groups/{group-id}' \
  --header 'Authorization: Bearer $OAUTH_TOKEN' \
  --header 'Content-Type: application/json' \
  --data '{
    "schemas": [
      "urn:ietf:params:scim:api:messages:2.0:PatchOp"
    ],
    "Operations": [
      {
        "op": "add",
        "value": {
          "members": [
            {
              "value": "{user-id}"
            }
          ]
        }
      }
    ]
  }'
```
