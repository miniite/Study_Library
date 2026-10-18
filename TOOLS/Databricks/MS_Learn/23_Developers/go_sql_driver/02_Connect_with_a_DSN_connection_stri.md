---
id: "TOOLS/Databricks/MS_Learn/23_Developers/go_sql_driver/02_Connect_with_a_DSN_connection_stri"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Go - Connect with a DSN connection string

[← Requirements + Getting started with the Databricks SQL Driver for Go](<01_Requirements_Getting_started_with.md>) · [Connect with the `NewConnector` function →](<03_Connect_with_the_NewConnector_func.md>) · section 2/8 of [Databricks SQL Driver for Go](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Demonstrates how to use the Databricks SQL Driver for Go, a Go library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To access clusters and SQL warehouses, use `sql.Open()` to create a database handle through a data source name (DSN) connection string. This code example retrieves the DSN connection string from an environment variable named `DATABRICKS_DSN`:

```go
package main

import (
  "database/sql"
  "os"
  _ "github.com/databricks/databricks-sql-go"
)

func main() {
  dsn := os.Getenv("DATABRICKS_DSN")

  if dsn == "" {
    panic("No connection string found. " +
          "Set the DATABRICKS_DSN environment variable, and try again.")
  }

  db, err := sql.Open("databricks", dsn)
  if err != nil {
    panic(err)
  }
  defer db.Close()

  if err := db.Ping(); err != nil {
    panic(err)
  }
}
```

To specify the DSN connection string in the correct format, see the DSN connection string examples in [Authentication](#authentication). For example, for Azure Databricks personal access token authentication, use the following syntax, where:

- `<personal-access-token>` is your Azure Databricks personal access token from the requirements.
- `<server-hostname>` is the **Server Hostname** value from the requirements.
- `<port-number>` is the **Port** value from the requirements, which is typically `443`.
- `<http-path>` is the **HTTP Path** value from the requirements.
- `<paramX=valueX>` is one or more [Optional parameters](#optional-parameters) listed later in this article.

```
token:<personal-access-token>@<server-hostname>:<port-number>/<http-path>?<param1=value1>&<param2=value2>
```

For example, for a cluster:

```
token:dapi12345678901234567890123456789012@adb-1234567890123456.7.azuredatabricks.net:443/sql/protocolv1/o/1234567890123456/1234-567890-abcdefgh
```

For example, for a SQL warehouse:

```
token:dapi12345678901234567890123456789012@adb-1234567890123456.7.azuredatabricks.net:443/sql/1.0/endpoints/a1b234c5678901d2
```

Note

As a security best practice, you should not hard-code this DSN connection string into your Go code. Instead, you should retrieve this DSN connection string from a secure location. For example, the code example earlier in this article used an environment variable.

### Optional parameters

- Supported optional connection parameters can be specified in `<param=value>`. Some of the more frequently used ones include:
  - `catalog`: Sets the initial catalog name in the session.
  - `schema`: Sets the initial schema name in the session.
  - `maxRows`: Sets up the maximum number of rows fetched per request. The default is `10000`.
  - `timeout`: Adds the timeout (in seconds) for the server query execution. The default is no timeout.
  - `userAgentEntry`: Used to identify partners. For more information, see your partner's documentation.
- Supported optional session parameters can be specified in `param=value`. Some of the more frequently used ones include:
  - `ansi_mode`: A Boolean string. `true` for session statements to adhere to rules specified by the ANSI SQL specification. The system default is false.
  - `timezone`: A string, for example `America/Los_Angeles`. Sets the timezone of the session. The system default is UTC.
  - `query_tags`: A string of comma-separated key:value pairs to attach to SQL queries for tracking in `system.query.history`, for example, `team:engineering,dashboard:abc123`.

For example, for a SQL warehouse:

```
token:dapi12345678901234567890123456789012@adb-1234567890123456.7.azuredatabricks.net:443/sql/1.0/endpoints/a1b234c5678901d2?catalog=hive_metastore&schema=example&maxRows=100&timeout=60&timezone=America/Sao_Paulo&ansi_mode=true&query_tags=team:engineering,env:prod
```
