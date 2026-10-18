---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_sql_connector/03_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Connector for Python - Examples

[← Authentication](<02_Authentication.md>) · [Use the Statement Execution API →](<04_Use_the_Statement_Execution_API.md>) · section 3/8 of [Databricks SQL Connector for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Demonstrates how to use the Databricks SQL Connector for Python, a Python library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following code examples demonstrate how to use the Databricks SQL Connector for Python to query and insert data, query metadata, manage cursors and connections, manage files in Unity Catalog, and configure logging.

Note

The following code examples demonstrate how to use an Azure Databricks personal access token for authentication. To use a different authentication type, see [Authentication](#authentication).

These code example retrieve their `server_hostname`, `http_path`, and `access_token` connection variable values from these environment variables:

- `DATABRICKS_SERVER_HOSTNAME`, which represents the **Server Hostname** value from the requirements.
- `DATABRICKS_HTTP_PATH`, which represents the **HTTP Path** value from the requirements.
- `DATABRICKS_TOKEN`, which represents your access token from the requirements.

### Set User-Agent

The following code example demonstrates how to set the User-Agent application `product_name` for usage tracking.

```python
from databricks import sql
import os

with sql.connect(server_hostname   = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
                 http_path         = os.getenv("DATABRICKS_HTTP_PATH"),
                 access_token      = os.getenv("DATABRICKS_TOKEN"),
                 user_agent_entry = "product_name") as connection:
  with connection.cursor() as cursor:
    cursor.execute("SELECT 1 + 1")
    result = cursor.fetchall()

    for row in result:
      print(row)
```

### Query data

The following code example demonstrates how to call the Databricks SQL Connector for Python to run a basic SQL command on all-purpose compute or SQL warehouse. This command returns the first two rows from the `trips` table in the `samples` catalog's `nyctaxi` schema.

```python
from databricks import sql
import os

with sql.connect(server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
                 http_path       = os.getenv("DATABRICKS_HTTP_PATH"),
                 access_token    = os.getenv("DATABRICKS_TOKEN")) as connection:

  with connection.cursor() as cursor:
    cursor.execute("SELECT * FROM samples.nyctaxi.trips LIMIT ?", [2])
    result = cursor.fetchall()

    for row in result:
      print(row)
```

### Query tags

The following examples show how to attach key-value tags to your SQL queries for tracking and analytics purposes. Query tags appear in the `system.query.history` table.

**Minimum version:** v4.1.3 (session-level), v4.2.6 (statement-level)

**Session-level tags:**

```python
from databricks import sql
import os

with sql.connect(
    server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
    http_path       = os.getenv("DATABRICKS_HTTP_PATH"),
    access_token    = os.getenv("DATABRICKS_TOKEN"),
    query_tags = {"team": "engineering", "dashboard": "abc123", "env": "prod"}
) as connection:
    with connection.cursor() as cursor:
        cursor.execute("SELECT * FROM samples.nyctaxi.trips LIMIT ?", [2])
        result = cursor.fetchall()
        for row in result:
            print(row)
```

**Statement-level tags:**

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
            "SELECT * FROM samples.nyctaxi.trips LIMIT ?",
            parameters=[2],
            query_tags={"team": "engineering", "dashboard": "abc123", "env": "prod"}
        )
        result = cursor.fetchall()
        for row in result:
            print(row)
```

### Insert data

The following example demonstrates how to insert small amounts of data (thousands of rows):

```python
from databricks import sql
import os

with sql.connect(server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
                 http_path       = os.getenv("DATABRICKS_HTTP_PATH"),
                 access_token    = os.getenv("DATABRICKS_TOKEN")) as connection:

  with connection.cursor() as cursor:
    cursor.execute("CREATE TABLE IF NOT EXISTS squares (x int, x_squared int)")

    squares = [(i, i * i) for i in range(100)]

    cursor.executemany("INSERT INTO squares VALUES (?, ?)", squares)

    cursor.execute("SELECT * FROM squares LIMIT ?", [10])

    result = cursor.fetchall()

    for row in result:
      print(row)
```

For large amounts of data, you should first upload the data to cloud storage and then execute the [COPY INTO](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-copy-into) command.

### Query metadata

There are dedicated methods for retrieving metadata. The following example retrieves metadata about columns in a sample table:

```python
from databricks import sql
import os

with sql.connect(server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
                 http_path       = os.getenv("DATABRICKS_HTTP_PATH"),
                 access_token    = os.getenv("DATABRICKS_TOKEN")) as connection:

  with connection.cursor() as cursor:
    cursor.columns(schema_name="default", table_name="squares")
    print(cursor.fetchall())
```

### Manage cursors and connections

It is a best practice to close any connections and cursors that are no longer in use. This frees resources on Azure Databricks all-purpose compute and Databricks SQL warehouses.

You can use a context manager (the `with` syntax used in previous examples) to manage the resources, or explicitly call `close`:

```python
from databricks import sql
import os

connection = sql.connect(server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
                         http_path       = os.getenv("DATABRICKS_HTTP_PATH"),
                         access_token    = os.getenv("DATABRICKS_TOKEN"))

cursor = connection.cursor()

cursor.execute("SELECT * from range(10)")
print(cursor.fetchall())

cursor.close()
connection.close()
```

### Manage files in Unity Catalog volumes

The Databricks SQL Connector enables you to write local files to Unity Catalog [volumes](<../../06_Data_guides/volumes/_index.md>), download files from volumes, and delete files from volumes, as shown in the following example:

```python
from databricks import sql
import os

# For writing local files to volumes and downloading files from volumes,
# you must set the staging_allowed_local_path argument to the path to the
# local folder that contains the files to be written or downloaded.
# For deleting files in volumes, you must also specify the
# staging_allowed_local_path argument, but its value is ignored,
# so in that case its value can be set for example to an empty string.
with sql.connect(server_hostname            = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
                 http_path                  = os.getenv("DATABRICKS_HTTP_PATH"),
                 access_token               = os.getenv("DATABRICKS_TOKEN"),
                 staging_allowed_local_path = "/tmp/") as connection:

  with connection.cursor() as cursor:

    # Write a local file to the specified path in a volume.
    # Specify OVERWRITE to overwrite any existing file in that path.
    cursor.execute(
      "PUT '/tmp/my-data.csv' INTO '/Volumes/main/default/my-volume/my-data.csv' OVERWRITE"
    )

    # Download a file from the specified path in a volume.
    cursor.execute(
      "GET '/Volumes/main/default/my-volume/my-data.csv' TO '/tmp/my-downloaded-data.csv'"
    )

    # Delete a file from the specified path in a volume.
    cursor.execute(
      "REMOVE '/Volumes/main/default/my-volume/my-data.csv'"
    )
```

### Configure logging

The Databricks SQL Connector uses Python's [standard logging module](https://docs.python.org/3/library/logging.html). The following example configures the logging level and generates a debug log:

```python
from databricks import sql
import os, logging

logging.getLogger("databricks.sql").setLevel(logging.DEBUG)
logging.basicConfig(filename = "results.log",
                    level    = logging.DEBUG)

connection = sql.connect(server_hostname = os.getenv("DATABRICKS_SERVER_HOSTNAME"),
                         http_path       = os.getenv("DATABRICKS_HTTP_PATH"),
                         access_token    = os.getenv("DATABRICKS_TOKEN"))

cursor = connection.cursor()

cursor.execute("SELECT * from range(10)")

result = cursor.fetchall()

for row in result:
   logging.debug(row)

cursor.close()
connection.close()
```
