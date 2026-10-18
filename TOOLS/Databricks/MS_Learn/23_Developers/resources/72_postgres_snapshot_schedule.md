---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/72_postgres_snapshot_schedule"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - postgres\_snapshot\_schedule

[← postgres\_role](<71_postgres_role.md>) · [postgres\_synced\_table →](<73_postgres_synced_table.md>) · section 72/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 72/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**`Type: Map`**

The Postgres snapshot schedule resource allows you to define automatic-snapshot schedules for a branch of a [Lakebase Autoscaling project](#postgres_projects) in a bundle.

Note

Using Declarative Automation Bundles to define Postgres snapshot schedules is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 1.16.0*

```yaml
postgres_snapshot_schedules:
  <postgres_snapshot_schedule-name>:
    <postgres_snapshot_schedule-field-name>: <postgres_snapshot_schedule-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `branch` | String | Required. The branch whose automatic-snapshot schedule this manages. Format: `projects/{project_id}/branches/{branch_id}`. *Added in Databricks CLI version 1.16.0* |
| `lifecycle` | Map | Settings that control the deployment lifecycle of the resource, such as preventing it from being destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.16.0* |
| `schedule` | Sequence | The cadences at which automatic snapshots are taken. An empty set disables automatic snapshots. When several cadences fire together, one snapshot is taken and retained for the longest of their retentions. See [postgres\_snapshot\_schedule.schedule](#postgres_snapshot_schedule-schedule). *Added in Databricks CLI version 1.16.0* |

### postgres\_snapshot\_schedule.schedule

**`Type: Sequence`**

The cadences at which automatic snapshots are taken.

*Added in Databricks CLI version 1.16.0*

Each item specifies one snapshot cadence (`daily_schedule`, `weekly_schedule`, or `monthly_schedule`) and its `retention`:

| Key | Type | Description |
| --- | --- | --- |
| `daily_schedule` | Map | Take a snapshot once per day. *Added in Databricks CLI version 1.16.0* |
| `monthly_schedule` | Map | Take a snapshot once per month. *Added in Databricks CLI version 1.16.0* |
| `retention` | String | Required. How long snapshots from this cadence are kept before automatic deletion. Must be at least 1 hour. Applied when a snapshot is taken; not retroactive, so changing it affects only later snapshots. *Added in Databricks CLI version 1.16.0* |
| `weekly_schedule` | Map | Take a snapshot once per week. *Added in Databricks CLI version 1.16.0* |
