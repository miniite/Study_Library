---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/snapshots/02_Create_a_backup_schedule"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Snapshots - Create a backup schedule

[← When to use snapshots + Create a snapshot](<01_When_to_use_snapshots_Create_a_sna.md>) · [Get and list snapshots →](<03_Get_and_list_snapshots.md>) · section 2/6 of [Snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Create, restore, and manage Lakebase snapshots in the UI or with the API — point-in-time backups for development, testing, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Schedule automated snapshots to run at regular intervals (daily, weekly, or monthly) to ensure consistent backups without manual intervention. Backup schedules are configured per branch and only apply to root branches. The limit on manual snapshots (see [Project limits](<../manage_projects.md#limits>)) does not apply to scheduled snapshots.

Each root branch has a single backup schedule that holds a list of cadences. You read the schedule and replace its cadences in place. There is no separate create or delete operation, and setting an empty list disables automated snapshots. Configure the schedule in the Lakebase App, or programmatically with the backup schedule API from the Python SDK, Java SDK, Databricks CLI, Terraform, Databricks Asset Bundles, or curl.

Note

Programmatic access to backup schedules is in Beta and available to all Lakebase workspaces.

### UI

To create or modify a backup schedule:

1. From the **Backup & Restore** page in your project, click **Edit schedule** to open the backup schedule configuration dialog.

   ![Edit backup schedule button](<../../_media/edit_snapshot_schedule_5ec240_6e3f11.png>)
2. Select a schedule frequency from the following options:

   - **No schedule** – Disables automated snapshots (default)
   - **Daily** – Creates a snapshot every day at a specified time
   - **Weekly** – Creates a snapshot on a specific day of the week
   - **Monthly** – Creates a snapshot on a specific day of the month

   ![Backup schedule frequency options](<../../_media/snapshot_schedule_menu_8f0018_44bfe1.png>)
3. Configure the schedule details based on your selected frequency. Specify how often you want to create snapshots and how long to keep them.

Once configured, snapshots created by the schedule appear on the **Backup & Restore** page with a label indicating they were created automatically.

### Python SDK

Read the schedule with `get_snapshot_schedule`, and set its cadences with `update_snapshot_schedule`. `update_snapshot_schedule` takes the schedule's resource name as its `name` argument and replaces the entire set of cadences. To set a weekly cadence that keeps each snapshot for 7 days, run the following:

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import (
    SnapshotSchedule,
    ScheduleCadence,
    WeeklySchedule,
    DayOfWeek,
    Duration,
    FieldMask,
)

w = WorkspaceClient()

schedule = SnapshotSchedule(
    name="projects/my-project/branches/main/snapshot-schedule",
    schedule=[
        ScheduleCadence(
            weekly_schedule=WeeklySchedule(day_of_week=DayOfWeek.MONDAY, hour=3),
            retention=Duration(seconds=604800),  # 7 days
        )
    ],
)

w.postgres.update_snapshot_schedule(
    name="projects/my-project/branches/main/snapshot-schedule",
    snapshot_schedule=schedule,
    update_mask=FieldMask(field_mask=["schedule"]),
)

print("Schedule updated.")
```

To read the current schedule, run the following:

```python
schedule = w.postgres.get_snapshot_schedule(
    name="projects/my-project/branches/main/snapshot-schedule"
)

for cadence in schedule.schedule:
    print(cadence)
```

### Java SDK

To set a weekly cadence that keeps each snapshot for 7 days, run the following:

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;
import com.google.protobuf.Duration;
import java.util.List;

WorkspaceClient w = new WorkspaceClient();

ScheduleCadence cadence = new ScheduleCadence()
    .setWeeklySchedule(new WeeklySchedule().setDayOfWeek(DayOfWeek.MONDAY).setHour(3))
    .setRetention(Duration.newBuilder().setSeconds(604800L).build());  // 7 days

SnapshotSchedule schedule = new SnapshotSchedule()
    .setName("projects/my-project/branches/main/snapshot-schedule")
    .setSchedule(List.of(cadence));

SnapshotSchedule result = w.postgres().updateSnapshotSchedule(
    new UpdateSnapshotScheduleRequest()
        .setName("projects/my-project/branches/main/snapshot-schedule")
        .setSnapshotSchedule(schedule)
        .setUpdateMask("schedule")
).waitForCompletion();

System.out.println("Schedule updated: " + result.getName());
```

### CLI

Requires Databricks CLI 1.16.0 and above. Read the schedule with `get-snapshot-schedule`, and set it with `update-snapshot-schedule`. The second argument is the update mask, which must be `schedule`. Setting the schedule replaces the entire set of cadences and is a long-running operation, so the command waits for it to complete unless you pass `--no-wait`.

To read the current schedule, run the following:

```bash
databricks postgres get-snapshot-schedule \
  projects/my-project/branches/main/snapshot-schedule
```

To set a weekly cadence that keeps each snapshot for 7 days, run the following:

```bash
databricks postgres update-snapshot-schedule \
  projects/my-project/branches/main/snapshot-schedule \
  schedule \
  --json '{
    "schedule": [
      { "weekly_schedule": { "day_of_week": "MONDAY", "hour": 3 }, "retention": "604800s" }
    ]
  }'
```

To disable automated snapshots, set an empty schedule:

```bash
databricks postgres update-snapshot-schedule \
  projects/my-project/branches/main/snapshot-schedule \
  schedule \
  --json '{ "schedule": [] }'
```

### Terraform

Manage the schedule with a `databricks_postgres_snapshot_schedule` resource. Set `parent` to the branch resource name; the schedule's own `name` is derived from it. The `schedule` attribute is a list of cadences, and applying the resource replaces the branch's cadence set:

```hcl
resource "databricks_postgres_snapshot_schedule" "this" {
  parent = "projects/my-project/branches/main"

  schedule = [{
    weekly_schedule = {
      day_of_week = "MONDAY"
      hour        = 3
    }
    retention = "604800s" # 7 days
  }]
}
```

### Databricks Asset Bundles

Define the schedule under the `postgres_snapshot_schedules` key in your bundle configuration. Set `branch` to the branch resource name. Deploying the bundle replaces the branch's cadence set:

```yaml
resources:
  postgres_snapshot_schedules:
    main_schedule:
      branch: projects/my-project/branches/main
      schedule:
        - weekly_schedule:
            day_of_week: MONDAY
            hour: 3
          retention: 604800s # 7 days
```

### curl

Read the schedule with `GET`, and set it with `PATCH`. The update replaces the entire cadence set, so include every cadence you want to keep, and pass `update_mask=schedule`.

To read the current schedule, run the following:

```bash
curl "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/main/snapshot-schedule" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```

Updating the schedule is a long-running operation. To set a weekly cadence that keeps each snapshot for 7 days, run the following:

```bash
curl -X PATCH "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/main/snapshot-schedule?update_mask=schedule" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "schedule": [
      { "weekly_schedule": { "day_of_week": "MONDAY", "hour": 3 }, "retention": "604800s" }
    ]
  }'
```

Poll the returned operation until `done` is `true`. See [Long-running operations](<../api_usage/_index.md>). The completed operation's `response` unpacks to the `SnapshotSchedule`.

To disable automated snapshots, set an empty schedule:

```bash
curl -X PATCH "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/main/snapshot-schedule?update_mask=schedule" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{ "snapshot_schedule": { "schedule": [] } }'
```

### Cadence and retention reference

Each cadence in a schedule is exactly one of the following recurrences, taken at a whole hour in UTC. Minutes and seconds aren't supported.

- **Daily**: set `hour` (0–23).
- **Weekly**: set `day_of_week` (`MONDAY` through `SUNDAY`) and `hour` (0–23).
- **Monthly**: set `day` (1–31, clamped to the last day of shorter months) and `hour` (0–23).

Each cadence also sets a `retention` duration, after which its snapshots expire:

- Retention must be at least 1 hour and at most 35 days.
- Retention applies when a snapshot is taken and isn't retroactive. Existing snapshots keep their original expiration. Only snapshots taken after the change use the new retention.
- If more than one cadence is due in the same window, Lakebase creates a single snapshot and keeps it for the longest retention among the matching cadences.

Reading and updating the schedule both require the `CAN_USE` permission on the project.

### Snapshot retention

Snapshots are automatically deleted after their retention period expires. You can adjust retention settings at any time by editing the schedule. Keep in mind:

- Shorter retention periods help manage how many scheduled snapshots are retained.
- Deleted snapshots can't be recovered
- Manual snapshots aren't affected by backup schedule retention settings
