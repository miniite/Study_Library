---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/register_uc/04_Unregister_a_database"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Register a Lakebase database in Unity Catalog - Unregister a database

[← Explore registered databases](<03_Explore_registered_databases.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Register a Lakebase database in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Register your Lakebase database in Unity Catalog to enable unified governance and cross-source queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unregistering removes the catalog from Unity Catalog but does not affect your Lakebase database. The database remains accessible through Lakebase and direct Postgres connections.

### UI

Select the catalog in Catalog Explorer, click the ![Dots circle icon.](<../../_media/dotscircleicon_6f2685_b73912.svg>), and select **Delete**.

### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

w.postgres.delete_catalog("catalogs/my-catalog").wait()
```

### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;

WorkspaceClient w = new WorkspaceClient();

w.postgres().deleteCatalog("catalogs/my-catalog").waitForCompletion();
```

### curl

```bash
curl -X DELETE "https://your-workspace.cloud.databricks.com/api/2.0/postgres/catalogs/my-catalog" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

Note

If you created synced tables from the registered database, delete those tables first. Each source table can only be used to create 20 synced tables, and synced tables pending deletion count toward this limit.
