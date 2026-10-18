---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/84_Common_objects"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - Common objects

[← volume (Unity Catalog)](<83_volume_Unity_Catalog.md>) · [overview ↑](<_index.md>) · section 84/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 84/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### grant

**`Type: Map`**

Defines the principal and privileges to grant to that principal. For more information about grants, see [Show, grant, and revoke privileges](<../../27_Unity_Catalog/manage_privileges/_index.md>).

| Key | Type | Description |
| --- | --- | --- |
| `principal` | String | The name of the principal that will be granted privileges. This can be a user, group, or service principal. |
| `privileges` | Sequence | The privileges to grant to the specified entity. Valid values depend on the resource type (for example, `SELECT`, `MODIFY`, `CREATE`, `USAGE`, `READ_FILES`, `WRITE_FILES`, `EXECUTE`, `ALL_PRIVILEGES`). |

#### Example

The following example defines a Unity Catalog schema with grants:

```yaml
resources:
  schemas:
    my_schema:
      name: test-schema
      grants:
        - principal: users
          privileges:
            - SELECT
        - principal: my_team
          privileges:
            - MANAGE
      catalog_name: main
```

### lifecycle

**`Type: Map`**

Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed.

*Added in Databricks CLI version 0.268.0*

| Key | Type | Description |
| --- | --- | --- |
| `prevent_destroy` | Boolean | Lifecycle setting to prevent the resource from being destroyed. *Added in Databricks CLI version 0.268.0* |
| `started` | Boolean | Lifecycle setting to deploy the resource in started mode. Only supported for apps, clusters, and sql\_warehouses in [direct deployment mode](<../direct.md>). *Added in Databricks CLI version 0.297.0* (apps) *Added in Databricks CLI version 1.1.0* (clusters) *Added in Databricks CLI version 1.2.0* (sql\_warehouses) |
| `triggers` | Sequence | Conditions that re-fire the run, in addition to configuration changes. Only supported for `job_run`. *Added in Databricks CLI version 1.13.0* |
