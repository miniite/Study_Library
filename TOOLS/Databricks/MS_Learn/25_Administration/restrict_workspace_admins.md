---
id: "TOOLS/Databricks/MS_Learn/25_Administration/restrict_workspace_admins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/restrict-workspace-admins"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Restrict workspace admins

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/restrict-workspace-admins)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to restrict workspace admins from changing ownership of objects in their workspace to other users or service principals.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/restrict-workspace-admins](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/restrict-workspace-admins); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `RestrictWorkspaceAdmins` setting lets account admins restrict workspace admin permissions. It has two independent fields:

- **`status`**: Restricts workspace admins from changing ownership of jobs, queries, and legacy alerts to other users or service principals.
- **`disable_gov_tag_creation`**: Prevents workspace admins from creating governed tags.

Changing one field does not affect the other.

## Restrict ownership and token permissions

The `status` field has two possible values:

- `ALLOW_ALL` means that the field is disabled, and workspace admins can perform all actions listed under [Default permissions](#default-permissions).
- `RESTRICT_TOKENS_AND_JOB_RUN_AS` means that the field is enabled, and workspace admins are restricted to actions listed under [Restricted permissions](#restricted-permissions).

### Default permissions

When `status` is set to `ALLOW_ALL`, workspace admins have the following permissions:

- Can change a job owner to any user or service principal in their workspace.
- Can update a job's **Run as** setting to any user in their workspace or to any service principal where they have the **Service Principal User** role.
- Can change a query owner to any user in their workspace.
- Can change a [legacy alert](<../09_Data_warehousing/legacy/_index.md>) owner to any user in their workspace.

### Restricted permissions

When `status` is set to `RESTRICT_TOKENS_AND_JOB_RUN_AS`, workspace admins have the following permissions:

- Can only change a job, query, or legacy alert owner to themselves.
- Can update a job's **Run as** setting to themselves or to any service principal where they have the **Service Principal User** role.

### Enable or disable

To enable or disable the `status` field, you must be an account admin and a member of the workspace that you want to restrict. The following example uses the Databricks CLI v0.215.0.

The `RestrictWorkspaceAdmins` setting uses an `etag` field to ensure consistency. To enable or disable the setting, first issue a `GET` to receive an `etag` in response. You can update the setting using the `etag`. For example:

```bash
databricks settings restrict-workspace-admins get
```

Example response:

```json
{
  "etag": "<etag>",
  "restrict_workspace_admins": {
    "status": "ALLOW_ALL"
  },
  "setting_name": "default"
}
```

Copy the `etag` field from the response body and use it to update the `RestrictWorkspaceAdmins` setting. For example:

```bash
databricks settings restrict-workspace-admins update --json '{
  "setting": {
    "setting_name": "default",
    "restrict_workspace_admins": {
      "status": "RESTRICT_TOKENS_AND_JOB_RUN_AS"
    },
    "etag": "<etag>"
  },
  "allow_missing": true,
  "field_mask": "restrict_workspace_admins.status"
}'
```

Example response:

```json
{
  "etag": "<response-etag>",
  "restrict_workspace_admins": {
    "status": "RESTRICT_TOKENS_AND_JOB_RUN_AS"
  },
  "setting_name": "default"
}
```

To disable this field, set `status` to `ALLOW_ALL`.

You can also use the [Restrict Workspace Admins API](https://docs.databricks.com/api/workspace/restrictworkspaceadmins) or the [Databricks Terraform provider](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/restrict_workspace_admins_setting).

## Prevent workspace admins from creating governed tags

By default, workspace admins have permission to create governed tags. Account admins can revoke this permission by setting the `disable_gov_tag_creation` field on the `RestrictWorkspaceAdmins` setting. When `disable_gov_tag_creation` is set to true, workspace admins can no longer create governed tags unless an account admin explicitly grants them the CREATE permission. See [Manage permissions on governed tags](<../27_Unity_Catalog/manage_permissions.md>).

This field is scoped to a single workspace, and can be modified by account admins only. To disable governed tag creation across all workspaces in an account, account admins must apply this setting to each workspace individually.

`disable_gov_tag_creation` must be configured using the API or CLI. The following example shows how to configure the setting using the [Databricks CLI](https://github.com/databricks/cli).

The `RestrictWorkspaceAdmins` setting uses an `etag` field to ensure consistency. First, use the following CLI command to get the `etag` and current value of the setting:

```bash
databricks settings restrict-workspace-admins get
```

Example response:

```json
{
  "etag": "<etag>",
  "restrict_workspace_admins": {
    "status": "ALLOW_ALL",
    "disable_gov_tag_creation": false
  },
  "setting_name": "default"
}
```

Copy the `etag` from the response. Then, use this CLI command to enable the setting:

```bash
databricks settings restrict-workspace-admins update --json '{
  "setting": {
    "setting_name": "default",
    "restrict_workspace_admins": {
      "disable_gov_tag_creation": true,
      "status": "ALLOW_ALL"
    },
    "etag": "<etag>"
  },
  "allow_missing": true,
  "field_mask": "restrict_workspace_admins.disable_gov_tag_creation"
}'
```

To re-allow workspace admins to create governed tags, set `disable_gov_tag_creation` to `false`.
