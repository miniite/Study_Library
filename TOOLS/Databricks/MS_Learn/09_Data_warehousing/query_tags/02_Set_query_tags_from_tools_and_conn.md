---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/query_tags/02_Set_query_tags_from_tools_and_conn"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query tags - Set query tags from tools and connectors

[← Requirements + How query tags work](<01_Requirements_How_query_tags_work.md>) · [View query tags →](<03_View_query_tags.md>) · section 2/4 of [Query tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Apply custom key-value query tags to SQL workloads for grouping, filtering, and cost attribution on Databricks SQL warehouses and Lakehouse//RT compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/query-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections describe how to set query tags from each supported tool, connector, and driver.

Note

The connectors and drivers in this section describe setup for Databricks SQL warehouses. For the connection methods supported on [Lakehouse Real-Time](<../../18_Compute/real_time/_index.md>) (Lakehouse//RT), see [Connectivity](<../../18_Compute/real_time/04_Supported_features.md#connectivity>).

### Databricks SQL Statement Execution API (SEA)

Include the `query_tags` field in the request body of [POST /api/2.0/sql/statements](https://docs.databricks.com/api/workspace/statementexecution/executestatement) to apply statement-level tags. Tags set this way apply only to that statement execution.

```bash
curl -X POST "https://${DATABRICKS_HOST}/api/2.0/sql/statements" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "warehouse_id": "abc123",
    "statement": "SELECT * FROM samples.nyctaxi.trips LIMIT 10",
    "query_tags": [
        { "key": "team", "value": "engineering" },
        { "key": "env", "value": "prod" }
      ]
  }'
```

### dbt

Minimum version: dbt-databricks 1.11.0

The following reserved query tag keys are set automatically for all dbt runs and can't be overridden:

```json
{
  "@@dbt_model_name": "my_model",
  "@@dbt_core_version": "1.10.7",
  "@@dbt_databricks_version": "1.11.0",
  "@@dbt_materialized": "incremental"
}
```

Note

Default tags are subject to syntax limitations. Model names that include unescaped colons or commas result in `tag_invalid: true` in the system table.

You can add custom query tags at both project and model levels. Model configuration takes priority over connection configuration.

#### Project-level tag

File: `~/.dbt/profiles.yml`

```yaml
your_profile_name:
  target: dev
  outputs:
    dev:
      query_tags: '{"team": "marketing", "cost_center": "3000"}'
```

#### Model-level tag

File: `~/.dbt/dbt_project.yml`

```yaml
name: 'your_project'
version: '1.0.0'
config-version: 2
models:
  your_model:
    +query_tags: '{"team": "content-marketing"}'
```

#### Result with both configurations

When both project-level and model-level tags are set, the tags are merged. Model-level values override project-level values for the same key.

```json
  "team": "content-marketing",
  "cost_center": "3000",
  "@@dbt_model_name": "model.dev.your_model",
  "@@dbt_core_version": "1.10.7",
  "@@dbt_databricks_version": "1.11.0",
  "@@dbt_materialized": "incremental"
}
```

### Power BI

Minimum version: October 2025 release

1. Configure the connection to the warehouse.
2. Go to the Azure Databricks settings dialog.
   ![Databricks settings dialog in Power BI.](<../../_media/query_tag_powerbi_059249_e9b464.png>)
3. In the **Query tags** text box, enter query tags using the [session configuration parameter syntax](#session-config).
4. Click **OK**.

Note

Changing query tags and clicking **OK** starts a new session. Previously set tags are discarded.

#### Auto query tags

Auto query tags automatically attach Power BI context metadata to queries sent to Azure Databricks warehouses. As of the July 2026 Power BI service release, auto query tags are enabled automatically—no configuration is required to turn them on. Auto query tags are only available when using the [Arrow Database Connectivity (ADBC)](<../../24_Technology_partners/adbc.md>) driver. They are not supported with the ODBC driver, and they are not available when Power BI connects through the on-premises data gateway (the Power BI gateway).

Power BI automatically attaches the following reserved tags (prefixed with `@@`) to queries. The tags available depend on the Power BI connection mode:

| Tag key | DirectQuery | Import |
| --- | --- | --- |
| `@@powerbi_activity_id` | Yes | Yes |
| `@@powerbi_customer_tenant_id` | Yes | Yes |
| `@@powerbi_workspace_id` | Yes | Yes |
| `@@powerbi_dataset_id` | Yes | No |
| `@@powerbi_report_id` | Yes | No |
| `@@powerbi_visual_id` | Yes | No |

Note

Auto query tags are not attached to metadata queries (such as catalog or schema discovery queries) in any mode.

#### Turn off auto query tags

Auto query tags are on by default. To turn them off, modify the M query in the Power Query Editor to include `EnableAutoQueryTags="false"` in the connector call options.

```powerquery
let
    Source = Databricks.Catalogs(
        "adb-<workspace-id>.<random-number>.azuredatabricks.net",
        "/sql/1.0/warehouses/abc123",
        # highlight-next-line
        [Catalog=null, Database=null, EnableAutoQueryTags="false",
         EnableAutomaticProxyDiscovery=null, Implementation="2.0"]),
    samples_Database = Source{[Name="samples",Kind="Database"]}[Data],
    nyctaxi_Schema = samples_Database{[Name="nyctaxi",Kind="Schema"]}[Data],
    trips_Table = nyctaxi_Schema{[Name="trips",Kind="Table"]}[Data]
in
    trips_Table
```

### Tableau

Set query tags in Tableau using the Initial SQL feature.

1. Configure the connection to the warehouse.
2. Navigate to the **Initial SQL** tab.
3. Enter query tags using the [SET QUERY\_TAGS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-conf-mgmt-set-query-tags). You can include Tableau parameters in the key or value.
4. Click **Sign In** to save and authenticate.

Note

Changing the Initial SQL and clicking **Sign In** starts a new session. Previously set tags are discarded.

### Python Connector

Minimum version: v4.1.3 (session-level), v4.2.6 (statement-level)

#### Session-level tags

Pass the `query_tags` parameter when creating a connection. All statements in the session inherit these tags.

```python
from databricks import sql
import os

with sql.connect(
    server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
    http_path       = os.getenv("DATABRICKS_HTTP_PATH"),
    access_token    = os.getenv("DATABRICKS_TOKEN"),
    query_tags = {"team": "engineering", "dashboard": "abc123"}
) as connection:
    with connection.cursor() as cursor:
        cursor.execute("SELECT * FROM samples.nyctaxi.trips LIMIT 10")
        result = cursor.fetchall()
```

#### Statement-level tags

Pass `query_tags` to `cursor.execute()` to tag a single statement. Subsequent statements revert to the session-level tags.

```python
from databricks import sql
import os

with sql.connect(
    server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
    http_path       = os.getenv("DATABRICKS_HTTP_PATH"),
    access_token    = os.getenv("DATABRICKS_TOKEN"),
) as connection:
    with connection.cursor() as cursor:
        cursor.execute(
            "SELECT * FROM samples.nyctaxi.trips LIMIT 10",
            query_tags={"team": "engineering", "dashboard": "abc123"}
        )
        result = cursor.fetchall()
```

### Node.js Connector

Minimum version: v1.12.0

#### Session-level tags

Pass `queryTags` when opening a session. All statements in the session inherit these tags.

```javascript
const { DBSQLClient } = require('@databricks/sql');
const client = new DBSQLClient();

client
  .connect({
    host: process.env.DATABRICKS_SERVER_HOSTNAME,
    path: process.env.DATABRICKS_HTTP_PATH,
    token: process.env.DATABRICKS_TOKEN,
  })
  .then(async (client) => {
    const session = await client.openSession({
      queryTags: {
        team: 'engineering',
        env: 'prod',
      },
    });

    const queryOperation = await session.executeStatement('SELECT * FROM samples.nyctaxi.trips LIMIT 10');
    const result = await queryOperation.fetchAll();

    await queryOperation.close();
    await session.close();
    await client.close();
  })
  .catch((error) => {
    console.error(error);
  });
```

#### Statement-level tags

Pass `queryTags` to `executeStatement()` to tag a single statement. Subsequent statements revert to the session-level tags.

```javascript
const { DBSQLClient } = require('@databricks/sql');
const client = new DBSQLClient();

client
  .connect({
    host: process.env.DATABRICKS_SERVER_HOSTNAME,
    path: process.env.DATABRICKS_HTTP_PATH,
    token: process.env.DATABRICKS_TOKEN,
  })
  .then(async (client) => {
    const session = await client.openSession();

    const queryOperation = await session.executeStatement('SELECT * FROM samples.nyctaxi.trips LIMIT 10', {
      queryTags: {
        team: 'engineering',
        request_id: 'abc-123',
      },
    });
    const result = await queryOperation.fetchAll();

    await queryOperation.close();
    await session.close();
    await client.close();
  })
  .catch((error) => {
    console.error(error);
  });
```

### Go Connector

Minimum version: v1.9.0

#### DSN connection string

Include `query_tags` as a query parameter in the DSN string.

```go
package main
    "database/sql"
    "fmt"
    _ "github.com/databricks/databricks-sql-go"
)

func main() {
    dsn := "token:dapi1234@myworkspace.cloud.databricks.com:443/sql/1.0/endpoints/abc123?query_tags=team:engineering,env:prod"

    db, err := sql.Open("databricks", dsn)
    if err != nil {
        panic(err)
    }
    defer db.Close()

    rows, err := db.Query("SELECT * FROM samples.nyctaxi.trips LIMIT 10")
    if err != nil {
        panic(err)
    }
    defer rows.Close()
}
```

#### NewConnector with WithQueryTags

Use `WithQueryTags` to set session-level tags from a map. The connector handles serialization automatically.

```go
package main

import (
    "database/sql"
    "os"
    dbsql "github.com/databricks/databricks-sql-go"
)

func main() {
    connector, err := dbsql.NewConnector(
        dbsql.WithAccessToken(os.Getenv("DATABRICKS_ACCESS_TOKEN")),
        dbsql.WithServerHostname(os.Getenv("DATABRICKS_HOST")),
        dbsql.WithPort(443),
        dbsql.WithHTTPPath(os.Getenv("DATABRICKS_HTTP_PATH")),
        dbsql.WithQueryTags(map[string]string{
            "team": "engineering",
            "env":  "prod",
        }),
    )
    if err != nil {
        panic(err)
    }

    db := sql.OpenDB(connector)
    defer db.Close()

    rows, err := db.Query("SELECT * FROM samples.nyctaxi.trips LIMIT 10")
    if err != nil {
        panic(err)
    }
    defer rows.Close()
}
```

#### Statement-level tags

Use `driverctx.NewContextWithQueryTags` to attach tags to a single statement. Pass the resulting context to `QueryContext` or `ExecContext`.

```go
package main

import (
    "context"
    "database/sql"
    "os"
    dbsql "github.com/databricks/databricks-sql-go"
    "github.com/databricks/databricks-sql-go/driverctx"
)

func main() {
    connector, err := dbsql.NewConnector(
        dbsql.WithAccessToken(os.Getenv("DATABRICKS_ACCESS_TOKEN")),
        dbsql.WithServerHostname(os.Getenv("DATABRICKS_HOST")),
        dbsql.WithPort(443),
        dbsql.WithHTTPPath(os.Getenv("DATABRICKS_HTTP_PATH")),
    )
    if err != nil {
        panic(err)
    }

    db := sql.OpenDB(connector)
    defer db.Close()

    ctx := driverctx.NewContextWithQueryTags(context.Background(), map[string]string{
        "team":        "data-eng",
        "application": "etl-pipeline",
    })

    rows, err := db.QueryContext(ctx, "SELECT * FROM samples.nyctaxi.trips LIMIT 10")
    if err != nil {
        panic(err)
    }
    defer rows.Close()
}
```

### JDBC driver (OSS)

Minimum version: v3.0.3

#### Connection URL

Include `query_tags` directly in the JDBC connection URL string.

```java
String url = "jdbc:databricks://myworkspace.cloud.databricks.com:443/default;" +
             "httpPath=/sql/1.0/endpoints/abc123;" +
             "query_tags=team:engineering,env:prod;" +
             "AuthMech=3;UID=token;PWD=dapi1234";
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("SELECT * FROM samples.nyctaxi.trips LIMIT 10");
```

#### Properties object

You can also set `query_tags` using a `Properties` object.

```java
String url = "jdbc:databricks://myworkspace.cloud.databricks.com:443/default";
Properties properties = new Properties();
properties.put("httpPath", "/sql/1.0/endpoints/abc123");
properties.put("query_tags", "team:engineering,env:prod");
properties.put("UID", "token");
properties.put("PWD", "dapi1234");

Connection conn = DriverManager.getConnection(url, properties);
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("SELECT * FROM samples.nyctaxi.trips LIMIT 10");
```

### JDBC driver (Simba)

The Simba driver uses the parameter name `ssp_query_tags` instead of `query_tags`.

#### Connection URL

Include `ssp_query_tags` in the JDBC connection URL string.

```java
String url = "jdbc:databricks://myworkspace.cloud.databricks.com:443;" +
             "httpPath=/sql/1.0/endpoints/abc123;" +
             "ssp_query_tags=team:engineering,env:prod;" +
             "AuthMech=3;UID=token;PWD=dapi1234";

Connection conn = DriverManager.getConnection(url);
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("SELECT * FROM samples.nyctaxi.trips LIMIT 10");
```

#### Properties object

You can also set `ssp_query_tags` using a `Properties` object.

```java
String url = "jdbc:databricks://myworkspace.cloud.databricks.com:443";
Properties properties = new Properties();
properties.put("httpPath", "/sql/1.0/endpoints/abc123");
properties.put("ssp_query_tags", "team:engineering,env:prod");
properties.put("AuthMech", "3");
properties.put("UID", "token");
properties.put("PWD", "dapi1234");

Connection conn = DriverManager.getConnection(url, properties);
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("SELECT * FROM samples.nyctaxi.trips LIMIT 10");
```

### ODBC driver

Include the `ssp_query_tags` parameter in your ODBC connection configuration. You must also set `ApplySSPWithQueries=0` in the connection configuration.
