---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_monitor_api/04_Notifications"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a data profile using the API - Notifications

[← Schedule](<03_Schedule.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create a data profile using the API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Deprecated. Learn how to use the legacy quality\_monitors API to create a data profile for a table. Learn about the types of profiles available.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/create-monitor-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To set up notifications for a profile, use the `notifications` parameter of `create_monitor`:

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.dataquality import Monitor, DataProfilingConfig, SnapshotConfig, NotificationSettings, NotificationDestination

w = WorkspaceClient()
schema = w.schemas.get(full_name=f"{catalog}.{schema}")
table = w.tables.get(full_name=f"{catalog}.{schema}.{table_name}")

config = DataProfilingConfig(
 output_schema_id=schema.schema_id,
 snapshot=SnapshotConfig(),
 notification_settings=NotificationSettings(
        # Notify the given email when a monitoring refresh fails or times out.
        on_failure=NotificationDestination(
            email_addresses=["your_email@domain.com"]
        )
 )
)

info = w.data_quality.create_monitor(
   monitor=Monitor(
     object_type="table",
     object_id=table.table_id,
     data_profiling_config=config,
   ),
)
```

A maximum of 5 email addresses is supported per event type (for example, “on\_failure”).

## Control access to metric tables

The metric tables and dashboard created by a profile are owned by the user who created the profile. You can use Unity Catalog privileges to control access to metric tables. To share dashboards within a workspace, use the **Share** button at the upper-right of the dashboard.

## Delete a profile

To delete a profile:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
table = w.tables.get(full_name=f"{catalog}.{schema}.{table_name}")
w.data_quality.delete_monitor(object_type="table", object_id=table.table_id)
```

This command does not delete the profile tables and the dashboard created by the profile. You must delete those assets in a separate step, or you can save them in a different location.

## Example notebooks

The following example notebooks illustrate how to create a profile, refresh the profile, and examine the metric tables it creates.

## Notebook example: Time series profile

This notebook illustrates how to create a `TimeSeries` type profile.

#### TimeSeries profile example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/monitoring/timeseries-monitor.html)

## Notebook example: Inference profile (regression)

This notebook illustrates how to create a `InferenceLog` type profile for a regression problem.

#### Inference profile regression example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/monitoring/regression-monitor.html)

## Notebook example: Inference profile (classification)

This notebook illustrates how to create a `InferenceLog` type profile for a classification problem.

#### Inference profile classification example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/monitoring/classification-monitor.html)

## Notebook example: Snapshot profile

This notebook illustrates how to create a `Snapshot` type profile.

#### Snapshot profile example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/monitoring/snapshot-monitor.html)
