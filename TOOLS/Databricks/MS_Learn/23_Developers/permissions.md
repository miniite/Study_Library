---
id: "TOOLS/Databricks/MS_Learn/23_Developers/permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set permissions for resources in Declarative Automation Bundles

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/permissions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set permissions for resources in Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/permissions](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to set permissions for resources in Declarative Automation Bundles. For information about resources supported in bundles, see [Declarative Automation Bundles resources](<resources/_index.md>).

In Azure Databricks [bundle configuration files](<reference_7081ff/05_permissions.md#permissions>), you can define permissions at the top level to apply to all resources defined in the bundle, or you can define permissions to apply to specific resources.

Note

Permissions cannot overlap. In other words, permissions for a user, group, or service principal cannot be defined in both the top-level `permissions` mapping and within the `resources` mapping.

Tip

To prevent non-admin users from modifying assets after they are deployed, deploy your bundle to an immutable, read-only folder. See [immutable\_folder](<reference_7081ff/_index.md>).

## Define permissions to apply to all resources

You can define permissions to apply to all supported resources defined in `resources` using the top-level `permissions` mapping. Databricks recommends this approach for managing Declarative Automation Bundles resource permissions.

Permissions define the allowed permissions level for a `user_name`, `group_name`, or `service_principal_name`. Allowed top-level permission levels are `CAN_VIEW`, `CAN_MANAGE`, and `CAN_RUN`. For more information about the top-level `permissions` mapping, see [permissions](<reference_7081ff/05_permissions.md#permissions>).

The following example sets top-level permissions for the `dev` target. The user `someone@example.com` will have `CAN_RUN` permissions on `my-job`:

```yaml
bundle:
  name: my-bundle

resources:
  jobs:
    my-job:
      # ...

targets:
  dev:
    # ...
    permissions:
      - user_name: someone@example.com
        level: CAN_RUN
```

## Define permissions for a specific resource

You can use the `permissions` mapping in a dashboard, experiment, job, model, or pipeline definition in `resources` to define one or more permissions for that resource.

Each permission in the `permissions` mapping must include the following:

- Either `user_name`, `group_name`, or `service_principal_name`, set to the name of the user, group, or service principal, respectively.
- `level`, set to the name of the permission level. Allowed permission levels for each resource are the following:
  - [Alerts](<../26_Security_compliance/access_control/_index.md>): `CAN_EDIT`, `CAN_MANAGE`, `CAN_READ`, `CAN_RUN`
  - [Apps](<../26_Security_compliance/access_control/_index.md>): `CAN_MANAGE`, `CAN_USE`
  - [Clusters](<../26_Security_compliance/access_control/_index.md>): `CAN_ATTACH_TO`, `CAN_MANAGE`, `CAN_RESTART`
  - [Dashboards](<../26_Security_compliance/access_control/_index.md>): `CAN_EDIT`, `CAN_MANAGE`, `CAN_RUN`, `CAN_READ`\*
  - [Database instances](<../26_Security_compliance/access_control/_index.md>): `CAN_MANAGE`, `CAN_USE`, `CAN_CREATE`
  - [Genie agents](<../26_Security_compliance/access_control/_index.md>): `CAN_EDIT`, `CAN_MANAGE`, `CAN_RUN`, `CAN_VIEW`
  - [Experiments](<../26_Security_compliance/access_control/_index.md>): `CAN_EDIT`, `CAN_MANAGE`, `CAN_READ`, `CAN_RUN`
  - [Jobs](<../26_Security_compliance/access_control/_index.md>): `CAN_MANAGE`, `CAN_MANAGE_RUN`, `CAN_VIEW`, `IS_OWNER`
  - [Models](<../26_Security_compliance/access_control/_index.md>): `CAN_EDIT`, `CAN_MANAGE`, `CAN_MANAGE_STAGING_VERSIONS`, `CAN_MANAGE_PRODUCTION_VERSIONS`, `CAN_READ`
  - [Pipelines](<../26_Security_compliance/access_control/_index.md>): `CAN_MANAGE`, `CAN_RUN`, `CAN_VIEW`, `IS_OWNER`
  - [Secret scopes](<../26_Security_compliance/access_control/_index.md>): `READ`, `WRITE`, `MANAGE`
  - [SQL warehouse](<../26_Security_compliance/access_control/_index.md>): `CAN_MANAGE`, `CAN_USE`, `CAN_VIEW`, `CAN_MONITOR`, `IS_OWNER`

\* The workspace UI refers to view-only access as CAN VIEW, while the Permissions API uses CAN READ to represent the same level of access.

Important

Allowed permission levels for resources cannot necessarily be applied to resources using the top-level `permissions` mapping. For valid permission levels for the top-level `permissions` mapping, see [permissions](<reference_7081ff/05_permissions.md#permissions>).

The following syntax shows how to declare permissions for a resource type (in this example, pipelines) in the top-level `resources` mapping and in a `resources` mapping within a target:

```yaml
# ...
resources:
  pipelines:
    <some-programmatic-identifier-for-this-pipeline>:
      # ...
      permissions:
        - user_name: <user-name> # Or:
          group_name: <group-name-1> # Or:
          service_principal_name: <service-principal-name>
          level: <permission-level>
      # ...
```

```yaml
targets:
  <some-programmatic-identifier-for-this-target>:
    resources:
      pipelines:
        <some-programmatic-identifier-for-this-pipeline>:
          # ...
          permissions:
            - user_name: <user-name> # Or:
              group_name: <group-name> # Or:
              service_principal_name: <service-principal-name>
              level: <permission-level>
          # ...
    # ...
```

Any permissions that are declared for a resource in the top-level `resources` mapping are combined with any permissions that are declared for that same `resources` mapping in an individual target. For example, given the following `resources` mapping for the same resource at both the top level and in a target:

```yaml
bundle:
  name: my-bundle

resources:
  jobs:
    my-job:
      # ...
      permissions:
        - group_name: test-group
          level: CAN_VIEW
      # ...

targets:
  dev:
    # ...
    resources:
      jobs:
        my-job:
          # ...
          permissions:
            - user_name: someone@example.com
              level: CAN_MANAGE_RUN
          # ...
```

When you run `databricks bundle validate` for this example, the resulting graph is as follows:

```json
{
  "...": "...",
  "resources": {
    "jobs": {
      "my-job": {
        "permissions": [
          {
            "level": "CAN_VIEW",
            "group_name": "test-group"
          },
          {
            "level": "CAN_MANAGE_RUN",
            "user_name": "someone@example.com"
          }
        ],
        "...": "..."
      }
    }
  }
}
```

## Permissions order of precedence

If you have `permissions` defined in multiple places in your bundle configuration, the permissions granted to resources, workspace directories, and files specified in the bundle are in the following order:

1. The [permissions defined for the resource in the target deployment](<reference_7081ff/12_targets.md#targets>)
2. The [permissions defined for the target deployment](<reference_7081ff/12_targets.md#targets>)
3. The [permissions defined for the resource in the bundle](#define-specific-resource-permissions)
4. The [permissions defined in the bundle's top-level permissions](#define-toplevel-resource-permissions)

For example, in the following configuration, the group `test-group` will have `CAN_MANAGE` permissions for the job in the `dev` target, but `CAN_MANAGE_RUN` permissions for the job in the `prod` target:

```yaml
bundle:
  name: my-bundle

permissions:
  - group_name: test-group
    level: CAN_VIEW

resources:
  jobs:
    my-job:
      # ...
      permissions:
        - group_name: test-group
          level: CAN_MANAGE_RUN
      # ...

targets:
  dev:
    # ...
    resources:
      jobs:
        my-job:
          # ...
          permissions:
            - group_name: test-group
              level: CAN_MANAGE
          # ...
  prod:
    # ...
    resources:
      jobs:
        my-job:
          # ...
```
