---
id: "TOOLS/Databricks/MS_Learn/25_Administration/service_principal_acl/04_Manage_service_principal_roles_usi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Roles for managing service principals - Manage service principal roles using the Databricks CLI

[← Manage service principal roles using the workspace admin settings page](<03_Manage_service_principal_roles_usi.md>) · [overview ↑](<_index.md>) · section 4/4 of [Roles for managing service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to control access to service principals in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must have the **Service Principal Manager** role to manage roles on a service principal. You can use the Databricks CLI to manage roles. For information on installing and authenticating to the Databricks CLI, see [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

You can also manage service principal roles using the [Accounts Access Control API](https://docs.databricks.com/api/account/accountaccesscontrol). The Accounts Access Control API is supported through the Azure Databricks account and workspaces.

Account admins call the API on accounts.azuredatabricks.net (`{account-domain}/api/2.0/preview/accounts/{account_id}/access-control`).

Users with the **Service Principal Manager** role that are not account admins call the API on the workspace domain (`{workspace-domain}/api/2.0/preview/accounts/access-control/`).

### Grant roles on a service principal using the Databricks CLI

The Accounts Access Control API and CLI uses an `etag` field to ensure consistency. To grant or revoke service principal roles through the API, first issue a `GET` rule set command and receive an `etag` in response. You can then apply changes locally, and finally issue a `PUT` rule set with the `etag`.

For example, issue a `GET` rule set on the service principal that you want to grant access to by running the following command:

```bash
databricks account access-control get-rule-set accounts/<account-id>/servicePrincipals/<application-id>/ruleSets/default <etag>
```

Replace:

- `<account-id>` with the account ID.
- `<application-id>` with the service principal application ID.
- `<etag>` with “”

Example response:

```bash
{
  "etag":"<etag>",
  "grant_rules": [
    {
      "principals": [
        "users/user@example.com"
      ],
      "role":"roles/servicePrincipal.manager"
    },
    {
      "principals": [
        "users/user@example.com"
      ],
      "role":"roles/servicePrincipal.user"
    }
  ],
  "name":"<name>"
}
```

Copy the `etag` field from the response body for later use.

Then, you can make updates locally when you decide on the final state of the rules and then update the rule set using the etag. To grant the **Service principal: User** role to the user `user2@example.com`, run the following:

```bash
databricks account access-control update-rule-set --json '{
  "name": "accounts/<account-id>/servicePrincipals/<application-id>/ruleSets/default",
  "rule_set": {
      "name": "accounts/<account-id>/servicePrincipals/<application-id>/ruleSets/default",
      "grant_rules": [
        {
            "role": "roles/servicePrincipal.user",
            "principals": ["users/user2@example.com"]
        }
      ],
      "etag": "<etag>"
  }
}'
```

Replace:

- `<account-id>` with the account ID.
- `<application-id>` with the service principal application ID.
- `<etag>` with the etag that you copied from the last response.

Example response:

```bash
{
  "etag":"<new-etag>",
  "grant_rules": [
    {
      "principals": [
        "users/user2@example.com"
      ],
      "role":"roles/servicePrincipal.user"
    }
  ],
  "name":"accounts/<account-id>/servicePrincipals/<application-id>/ruleSets/default"
}
```

Important

Because this is a `PUT` method, all existing roles are overwritten. To keep any existing roles, you must add them to the `grant_roles` array.

### List the service principals that you can use

Using the Workspace Service Principals API, you can list the service principals that you have the user role on by filtering on `servicePrincipal/use`.

To list the service principals that you have the **Service Principal User** role on, run the following command:

```bash
databricks service-principals list -p WORKSPACE --filter "permission eq 'servicePrincipal/use'"
```

You can also list service principals using the [Workspace Service Principals API](https://docs.databricks.com/api/workspace/serviceprincipals/list).
