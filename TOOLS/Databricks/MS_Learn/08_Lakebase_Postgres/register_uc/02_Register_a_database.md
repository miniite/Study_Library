---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/register_uc/02_Register_a_database"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Register a Lakebase database in Unity Catalog - Register a database

[← Why register in Unity Catalog](<01_Why_register_in_Unity_Catalog.md>) · [Explore registered databases →](<03_Explore_registered_databases.md>) · section 2/5 of [Register a Lakebase database in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Register your Lakebase database in Unity Catalog to enable unified governance and cross-source queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### UI

1. Use the app switcher to go to **Analytics and AI**.
2. In Catalog Explorer, click the plus button and **Create a catalog**.
3. Enter a catalog name (for example, `lakebase_catalog`).
4. Select **Lakebase Postgres** as the catalog type, then select the **Autoscaling** option.
5. Select your project, branch, and Postgres database.
6. Click **Create**.

![Register LKB database in Unity Catalog](<../../_media/register_lakebase_uc_7d6aaa_6fbd2f.png>)

The catalog appears in Catalog Explorer, where you can find schemas, tables, and views, and query them using serverless compute.

### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Catalog, CatalogCatalogSpec

w = WorkspaceClient()

catalog = w.postgres.create_catalog(
    catalog=Catalog(spec=CatalogCatalogSpec(
        postgres_database="mydb",
        branch="projects/my-project/branches/production",
    )),
    catalog_id="my-catalog",
).wait()

print(f"Catalog registered: {catalog.name}")
```

### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;

WorkspaceClient w = new WorkspaceClient();

Catalog catalog = w.postgres().createCatalog(
    new CreateCatalogRequest()
        .setCatalogId("my-catalog")
        .setCatalog(new Catalog()
            .setSpec(new CatalogCatalogSpec()
                .setPostgresDatabase("mydb")
                .setBranch("projects/my-project/branches/production"))))
    .waitForCompletion();

System.out.println("Catalog registered: " + catalog.getName());
```

### curl

```bash
curl -X POST "https://your-workspace.cloud.databricks.com/api/2.0/postgres/catalogs?catalog_id=my-catalog" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "spec": {
      "postgres_database": "mydb",
      "branch": "projects/my-project/branches/production"
    }
  }'
```

This returns a long-running operation. Poll the returned `name` field until `done: true`. See [Long-running operations](<../api_usage/_index.md>). For authentication setup, see [Authentication](<../api_usage/_index.md>).
