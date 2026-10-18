---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/register_uc/03_Explore_registered_databases"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Register a Lakebase database in Unity Catalog - Explore registered databases

[← Register a database](<02_Register_a_database.md>) · [Unregister a database →](<04_Unregister_a_database.md>) · section 3/5 of [Register a Lakebase database in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Register your Lakebase database in Unity Catalog to enable unified governance and cross-source queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After registration, go to your catalog in Catalog Explorer to find schemas, tables, and views. Click any table to view schema details, sample data, and lineage information.

Unity Catalog automatically syncs metadata from your Lakebase database. When you add or modify tables in Lakebase, refresh the catalog view to see updates.

### Check registration status

To retrieve the current registration details for a catalog programmatically:

#### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

catalog = w.postgres.get_catalog("catalogs/my-catalog")
print(f"Database: {catalog.status.postgres_database}")
print(f"Branch: {catalog.status.branch}")
```

#### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.Catalog;

WorkspaceClient w = new WorkspaceClient();

Catalog catalog = w.postgres().getCatalog("catalogs/my-catalog");
System.out.println("Database: " + catalog.getStatus().getPostgresDatabase());
System.out.println("Branch: " + catalog.getStatus().getBranch());
```

#### curl

```bash
curl "https://your-workspace.cloud.databricks.com/api/2.0/postgres/catalogs/my-catalog" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

## Query registered databases

Query registered Lakebase databases from a serverless SQL warehouse or from notebooks and jobs running on serverless compute:

```sql
-- Query a registered Lakebase database
SELECT * FROM chatbot_catalog.public.conversations
WHERE created_at >= current_date - INTERVAL 7 DAYS;

-- Join Lakebase and lakehouse data
SELECT
  c.conversation_id,
  c.user_id,
  c.agent_response,
  u.user_name,
  u.subscription_tier
FROM chatbot_catalog.public.conversations c
JOIN main.user_analytics.users u
  ON c.user_id = u.user_id;
```

The read-only catalog ensures queries don't modify your Lakebase database through Unity Catalog. To modify data, use the Lakebase SQL Editor or connect directly to your database.

## Permissions and access control

Unity Catalog permissions control access to registered Lakebase databases:

- **Catalog ownership**: The user who registers the database becomes the catalog owner
- **Read access**: Grant `USE CATALOG` and `SELECT` privileges to allow others to query the database
- **Metastore administrator**: Metastore admins can manage all registered catalogs

To grant access to a registered database:

```sql
-- Grant read access to a group
GRANT USE CATALOG ON CATALOG chatbot_catalog TO `ai-engineering`;
GRANT SELECT ON CATALOG chatbot_catalog TO `ai-engineering`;
```

Permissions set in Unity Catalog control query access through serverless SQL warehouses and serverless compute. Direct connections to your Lakebase database use Postgres roles and permissions independently.
