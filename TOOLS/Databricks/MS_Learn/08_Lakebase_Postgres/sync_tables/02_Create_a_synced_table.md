---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/sync_tables/02_Create_a_synced_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve lakehouse data with synced tables - Create a synced table

[← What are synced tables? + How it works](<01_What_are_synced_tables_How_it_work.md>) · [Schedule or trigger subsequent syncs →](<03_Schedule_or_trigger_subsequent_syn.md>) · section 2/8 of [Serve lakehouse data with synced tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Serve lakehouse data through Lakebase for operational analytics and real-time applications
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Prerequisites

You need:

- A Databricks workspace with Lakebase enabled.
- A Lakebase project (see [Create a project](<../manage_projects.md#create-projects>)).
- A Unity Catalog table to sync.
- Permissions to create synced tables. You need **USE\_SCHEMA** and **CREATE\_TABLE** on any schema you use. To grant these privileges, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

For **Triggered** or **Continuous** modes, the source must provide a change data feed. Either enable legacy change data feed on an eligible Delta Lake source table, or use [automatic change data feed](#modes) for sources such as Apache Iceberg tables.

To enable write-time change data feed on a Delta source table, run:

```sql
ALTER TABLE your_catalog.your_schema.your_table
SET TBLPROPERTIES (delta.enableChangeDataFeed = true)
```

For capacity planning and data type compatibility, see [Data types and compatibility](#data-types) and [Capacity planning](#capacity).

#### UI

1. In Lakehouse, go to **Catalog** in the workspace sidebar and select the Unity Catalog table you want to sync.

   ![Catalog Explorer showing a selected table](<../../_media/reverse_etl_step1_catalog_7ee94d_8cd7c7.png>)
2. Click **Create** > **Synced table** from the table details view.

   ![Create button dropdown showing Synced table option](<../../_media/reverse_etl_create_dropdown_cdd22e_fed6ee.png>)
3. In the **Create synced table** dialog, configure the following sections, then click **Create**:

   **Destination**

   - **Name**: Select the catalog and schema for the synced table, then enter a table name. This creates both a Unity Catalog synced table and a Postgres table you can query. The catalog and schema lists only include Unity Catalog schemas where you have **USE\_SCHEMA** and **CREATE\_TABLE** privileges. If you don't see a schema you expect, confirm your permissions with your catalog admin.
   - **Lakebase Postgres Database**: Set **Database type** to **Autoscaling**, then select your **Project**, **Branch**, and **Postgres database**.

   **Synchronization settings**

   - **Sync mode**: Select **On-demand** or **Continuous**. For **On-demand**, expand **Advanced settings** and choose **Snapshot** or **Triggered**. See [sync modes](#modes) for guidance.
   - **LTAP Direct Writes**: (Optional) Select this checkbox to accelerate the initial load. This option is supported on Lakebase projects running Postgres 16, 17, or 18. See [Accelerated sync with LTAP Direct Writes](#ltap-direct-writes).

   **Pipeline settings**

   - **Pipeline**: Select **Create new** to create a pipeline for this synced table, or **Use existing** to reuse one.
   - **Serverless usage policy**: (Optional) Select a serverless usage policy for the sync pipeline.

   **Schema**

   - **Primary key**: Verify the primary key (usually auto-detected). Leave **Unique** selected if each primary key value is unique in the source. If primary key values can repeat, clear **Unique** and set a **Timeseries Key**.

     Important

     Columns in the primary key are not nullable in the synced table. Rows with nulls in primary key columns are *excluded from the sync*.
   - **Timeseries Key**: (Optional) When primary key values can repeat in the source, select a column to configure deduplication. The synced table then contains only the row with the latest timeseries key value for each primary key. For the failure mode without a timeseries key, see [Duplicate keys](#capacity).
   - **Customize column types**: (Optional) Override how source columns map to Postgres types. See [Custom type mappings](#custom-type-mappings).

   If you chose **Triggered** or **Continuous** and haven't enabled Change Data Feed yet, you'll see a warning with the exact command to run. For data type compatibility questions, see [Data types and compatibility](#data-types).
4. Monitor the synced table in **Catalog**. The **Overview** tab shows sync status, configuration, pipeline status, and last sync timestamp. Use **Sync now** for manual refresh.

#### CLI

```bash
databricks postgres create-synced-table my-catalog.sales.orders \
  --json '{
    "spec": {
      "source_table_full_name": "main.sales.orders",
      "branch": "projects/my-project/branches/production",
      "primary_key_columns": ["order_id"],
      "scheduling_policy": "SNAPSHOT",
      "postgres_database": "mydb",
      "create_database_objects_if_missing": true
    }
  }'
```

The `SYNCED_TABLE_ID` positional argument uses the format `catalog.schema.table`. In Postgres, the table `{table}` is created in schema `{schema}`, inside the database you set with `postgres_database` (here, `mydb`). The command waits for the operation to complete by default. For all available options, see [databricks postgres create-synced-table](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/postgres-commands#databricks-postgres-create-synced-table).

#### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import (
    SyncedTable,
    SyncedTableSyncedTableSpec,
    SyncedTableSyncedTableSpecSyncedTableSchedulingPolicy,
)

w = WorkspaceClient()

synced_table = w.postgres.create_synced_table(
    synced_table=SyncedTable(spec=SyncedTableSyncedTableSpec(
        source_table_full_name="main.sales.orders",
        branch="projects/my-project/branches/production",
        primary_key_columns=["order_id"],
        scheduling_policy=SyncedTableSyncedTableSpecSyncedTableSchedulingPolicy.SNAPSHOT,
        postgres_database="mydb",
        create_database_objects_if_missing=True,
    )),
    synced_table_id="my-catalog.sales.orders",
).wait()

print(f"Synced table created: {synced_table.name}")
```

The `synced_table_id` uses the format `catalog.schema.table` and becomes the Unity Catalog synced table name. In Postgres, the table `{table}` is created in schema `{schema}`, inside the database you set with `postgres_database` (here, `mydb`).

#### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;
import java.util.List;

WorkspaceClient w = new WorkspaceClient();

SyncedTable syncedTable = w.postgres().createSyncedTable(
    new CreateSyncedTableRequest()
        .setSyncedTableId("my-catalog.sales.orders")
        .setSyncedTable(new SyncedTable()
            .setSpec(new SyncedTableSyncedTableSpec()
                .setSourceTableFullName("main.sales.orders")
                .setBranch("projects/my-project/branches/production")
                .setPrimaryKeyColumns(List.of("order_id"))
                .setSchedulingPolicy(SyncedTableSyncedTableSpecSyncedTableSchedulingPolicy.SNAPSHOT)
                .setPostgresDatabase("mydb")
                .setCreateDatabaseObjectsIfMissing(true))))
    .waitForCompletion();

System.out.println("Synced table created: " + syncedTable.getName());
```

#### curl

```bash
curl -X POST "https://your-workspace.cloud.databricks.com/api/2.0/postgres/synced_tables?synced_table_id=my-catalog.sales.orders" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "spec": {
      "source_table_full_name": "main.sales.orders",
      "branch": "projects/my-project/branches/production",
      "primary_key_columns": ["order_id"],
      "scheduling_policy": "SNAPSHOT",
      "postgres_database": "mydb",
      "create_database_objects_if_missing": true
    }
  }'
```

This returns a long-running operation. Poll the returned `name` field until `done: true`. See [Long-running operations](<../api_usage/_index.md>). For authentication setup, see [Authentication](<../api_usage/_index.md>).
