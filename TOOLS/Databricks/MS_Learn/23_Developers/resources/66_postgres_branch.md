---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/66_postgres_branch"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - postgres\_branch

[← pipeline - pipeline.notifications](<65_pipeline_pipeline_notifications.md>) · [postgres\_catalog →](<67_postgres_catalog.md>) · section 66/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 66/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**`Type:Map`**

The Postgres branch resource allows you to define [Lakebase branches](https://docs.databricks.com/api/workspace/postgres/createbranch) in a bundle. You must also define corresponding [Postgres projects](#postgres_projects) and [compute endpoints](#postgres_endpoints).

*Added in Databricks CLI version 0.287.0*

```yaml
postgres_branches:
  <postgres_branch-name>:
    <postgres_branch-field-name>: <postgres_branches-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `branch_id` | String | The ID to use for the Branch. This becomes the final component of the branch's resource name. The ID is required and must be 1-63 characters long, start with a lowercase letter, and contain only lowercase letters, numbers, and hyphens. For example, `development` becomes `projects/my-app/branches/development`. *Added in Databricks CLI version 0.287.0* |
| `expire_time` | String | Absolute expiration timestamp. When set, the branch will expire at this time. *Added in Databricks CLI version 0.287.0* |
| `is_protected` | Boolean | When set to true, protects the branch from deletion and reset. Associated compute endpoints and the project cannot be deleted while the branch is protected. *Added in Databricks CLI version 0.287.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.287.0* |
| `no_expiry` | Boolean | Explicitly disable expiration. When set to true, the branch will not expire. If set to false, the request is invalid; provide either ttl or expire\_time instead. *Added in Databricks CLI version 0.287.0* |
| `parent` | String | The project where this branch will be created. Format: `projects/{project_id}` *Added in Databricks CLI version 0.287.0* |
| `purge_on_delete` | Boolean | Whether to purge the branch's data when it is deleted. *Added in Databricks CLI version 1.7.0* |
| `replace_existing` | Boolean | Whether to replace an existing branch that has the same ID when deploying. *Added in Databricks CLI version 1.0.0* |
| `source_branch` | String | The name of the source branch from which this branch was created (data lineage for point-in-time recovery). If not specified, defaults to the project's default branch. Format: `projects/{project_id}/branches/{branch_id}` *Added in Databricks CLI version 0.287.0* |
| `source_branch_lsn` | String | The Log Sequence Number (LSN) on the source branch from which this branch was created. *Added in Databricks CLI version 0.287.0* |
| `source_branch_time` | String | The point in time on the source branch from which this branch was created. *Added in Databricks CLI version 0.287.0* |
| `source_snapshot` | String | The snapshot this branch was created from. When set, the branch's data comes from the snapshot rather than a source branch, so `source_branch`, `source_branch_lsn`, and `source_branch_time` must be empty. The snapshot must be `AVAILABLE` and belong to this branch's project. Format: `projects/{project_id}/snapshots/{snapshot_id}` *Added in Databricks CLI version 1.16.0* |
| `ttl` | String | Relative time-to-live duration. When set, the branch will expire at creation\_time + ttl. *Added in Databricks CLI version 0.287.0* |

#### Example

See [postgres\_projects example](#postgres-example).
