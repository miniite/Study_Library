---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/69_postgres_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - postgres\_endpoint

[← postgres\_database](<68_postgres_database.md>) · [postgres\_project →](<70_postgres_project.md>) · section 69/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 69/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**`Type: Map`**

The Postgres endpoint resource allows you to define [Lakebase compute endpoints](https://docs.databricks.com/api/workspace/postgres/createendpoint) in a bundle. You must also define corresponding [Lakebase projects](#postgres_projects) and [Lakebase branches](#postgres_branches).

*Added in Databricks CLI version 0.287.0*

```yaml
postgres_endpoints:
  <postgres_endpoint-name>:
    <postgres_endpoint-field-name>: <postgres_endpoint-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `autoscaling_limit_max_cu` | Number | The maximum number of Compute Units. Minimum value is 0.5. *Added in Databricks CLI version 0.287.0* |
| `autoscaling_limit_min_cu` | Number | The minimum number of Compute Units. Minimum value is 0.5. *Added in Databricks CLI version 0.287.0* |
| `disabled` | Boolean | Whether to restrict connections to the compute endpoint. Enabling this option schedules a suspend compute operation. A disabled compute endpoint cannot be enabled by a connection or console action. *Added in Databricks CLI version 0.287.0* |
| `endpoint_id` | String | The ID to use for the Endpoint. This becomes the final component of the endpoint's resource name. The ID is required and must be 1-63 characters long, start with a lowercase letter, and contain only lowercase letters, numbers, and hyphens. For example, `primary` becomes `projects/my-app/branches/development/endpoints/primary`. *Added in Databricks CLI version 0.287.0* |
| `endpoint_type` | String | The endpoint type. A branch can only have one READ\_WRITE endpoint. Possible values: `ENDPOINT_TYPE_READ_WRITE`, `ENDPOINT_TYPE_READ_ONLY`. *Added in Databricks CLI version 0.287.0* |
| `group` | Map | The endpoint group configuration. See [postgres\_endpoint.group](#postgres_endpoint-group). |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.287.0* |
| `no_suspension` | Boolean | When set to true, explicitly disables automatic suspension (never suspend). Should be set to true when provided. *Added in Databricks CLI version 0.287.0* |
| `parent` | String | The branch where this Endpoint will be created. Format: `projects/{project_id}/branches/{branch_id}` *Added in Databricks CLI version 0.287.0* |
| `replace_existing` | Boolean | Whether to replace an existing compute endpoint that has the same ID when deploying. *Added in Databricks CLI version 1.0.0* |
| `settings` | Map | A collection of settings for a compute endpoint. *Added in Databricks CLI version 0.287.0* |
| `suspend_timeout_duration` | String | Duration of inactivity after which the compute endpoint is automatically suspended. If specified should be between 60s and 604800s (1 minute to 1 week). *Added in Databricks CLI version 0.287.0* |

### postgres\_endpoint.group

**`Type: Map`**

The endpoint group configuration.

| Key | Type | Description |
| --- | --- | --- |
| `enable_readable_secondaries` | Boolean | Whether to allow read-only connections to read-write endpoints. Only relevant for read-write endpoints where `group.max > 1`. |
| `max` | Integer | Required. The maximum number of computes in the endpoint group. Currently, this must be equal to `min`. Set to `1` for single compute endpoints, to disable High Availability (HA). To manually suspend all computes in an endpoint group, set `disabled` to `true` on the endpoint. |
| `min` | Integer | Required. The minimum number of computes in the endpoint group. Currently, this must be equal to `max`. This must be greater than or equal to `1`. |

#### Example

See [postgres\_projects example](#postgres-example).
