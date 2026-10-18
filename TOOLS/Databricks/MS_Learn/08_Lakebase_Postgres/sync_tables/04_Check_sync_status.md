---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/sync_tables/04_Check_sync_status"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve lakehouse data with synced tables - Check sync status

[← Schedule or trigger subsequent syncs](<03_Schedule_or_trigger_subsequent_syn.md>) · [Data types and compatibility →](<05_Data_types_and_compatibility.md>) · section 4/8 of [Serve lakehouse data with synced tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Serve lakehouse data through Lakebase for operational analytics and real-time applications
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To check the current state and last sync time of a synced table:

Note

During a sync, the pipeline performs all of its data processing while it reports the `INITIALIZING` event. A large sync can report `INITIALIZING` for the full run. This is expected and does not mean the pipeline is stuck.

### UI

In **Catalog**, navigate to your synced table and select the **Overview** tab. It shows the current sync state, pipeline status, and last sync timestamp.

### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

table = w.postgres.get_synced_table("synced_tables/my-catalog.sales.orders")
print(f"State: {table.status.detailed_state}")
print(f"Last sync: {table.status.last_sync_time}")
print(f"Message: {table.status.message}")
```

### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.SyncedTable;

WorkspaceClient w = new WorkspaceClient();

SyncedTable table = w.postgres().getSyncedTable("synced_tables/my-catalog.sales.orders");
System.out.println("State: " + table.getStatus().getDetailedState());
System.out.println("Last sync: " + table.getStatus().getLastSyncTime());
System.out.println("Message: " + table.getStatus().getMessage());
```

### curl

```bash
curl "https://your-workspace.cloud.databricks.com/api/2.0/postgres/synced_tables/my-catalog.sales.orders" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```
