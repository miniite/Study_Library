---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/sync_tables/08_Delete_a_synced_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve lakehouse data with synced tables - Delete a synced table

[← Ownership and permissions](<07_Ownership_and_permissions.md>) · [overview ↑](<_index.md>) · section 8/8 of [Serve lakehouse data with synced tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Serve lakehouse data through Lakebase for operational analytics and real-time applications
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deleting a synced table from Unity Catalog also drops the corresponding Postgres table.

### UI

In **Catalog**, find your synced table, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu, and select **Delete**.

### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

w.postgres.delete_synced_table("synced_tables/my-catalog.sales.orders").wait()
```

### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;

WorkspaceClient w = new WorkspaceClient();

w.postgres().deleteSyncedTable("synced_tables/my-catalog.sales.orders").waitForCompletion();
```

### curl

```bash
curl -X DELETE "https://your-workspace.cloud.databricks.com/api/2.0/postgres/synced_tables/my-catalog.sales.orders" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

## Catalog integration

- **Catalog duplication:**
  Creating a synced table in a standard catalog targeting a Postgres database that is also registered as a separate database catalog causes the synced table to appear in Unity Catalog under both the standard and the database catalogs.

## Other options

For syncing data into non-Databricks systems, see [Partner Connect reverse ETL solutions](<../../24_Technology_partners/reverse_etl.md>) such as Census or Hightouch.

## Additional resources

| Task | Description |
| --- | --- |
| [Create a project](<../get_started.md>) | Set up a Lakebase project |
| [Connect to your database](<../connect.md>) | Learn connection options for Lakebase |
| [Register database in Unity Catalog](<../register_uc/_index.md>) | Make your Lakebase data visible in Unity Catalog for unified governance and cross-source queries |
| [Unity Catalog integration](<../../27_Unity_Catalog/unity_catalog.md>) | Understand governance and permissions |
