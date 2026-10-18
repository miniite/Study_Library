---
id: "TOOLS/Databricks/MS_Learn/23_Developers/go_sql_driver/03_Connect_with_the_NewConnector_func"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Go - Connect with the `NewConnector` function

[← Connect with a DSN connection string](<02_Connect_with_a_DSN_connection_stri.md>) · [Authentication →](<04_Authentication.md>) · section 3/8 of [Databricks SQL Driver for Go](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Demonstrates how to use the Databricks SQL Driver for Go, a Go library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Alternatively, use `sql.OpenDB()` to create a database handle through a new connector object that is created with `dbsql.NewConnector()` (connecting to Azure Databricks clusters and SQL warehouses with a new connector object requires v1.0.0 or higher of the Databricks SQL Driver for Go). For example:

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
  )
  if err != nil {
    panic(err)
  }

  db := sql.OpenDB(connector)
  defer db.Close()

  if err := db.Ping(); err != nil {
    panic(err)
  }
}
```

To specify the correct set of `NewConnector` settings, see the examples in [Authentication](#authentication).

Note

As a security best practice, you should not hard-code your `NewConnector` settings into your Go code. Instead, you should retrieve these values from a secure location. For example, the preceding code uses environment variables.

Some of the more frequently used functional options include:

- `WithAccessToken(<access-token>)`: Your Azure Databricks personal access token from the requirements. Required `string`.
- `WithServerHostname(<server-hostname>)`: The **Server Hostname** value from the requirements. Required `string`.
- `WithPort(<port>)`: The server's port number, typically `443`. Required `int`.
- `WithHTTPPath(<http-path>)`: The **HTTP Path** value from the requirements. Required `string`.
- `WithInitialNamespace(<catalog>, <schema>)`:The catalog and schema name in the session. Optional `string, string`.
- `WithMaxRows(<max-rows>)`: The maximum number of rows fetched per request. The default is `10000.` Optional `int`.
- `WithSessionParams(<params-map>)`: The session parameters including "timezone", "ansi\_mode", and "query\_tags". Optional `map[string]string`.
- `WithTimeout(<timeout>)`. The timeout (in `time.Duration`) for the server query execution. The default is no timeout. Optional.
- `WithUserAgentEntry(<isv-name-plus-product-name>)`. Used to identify partners. For more information, see your partner's documentation. Optional `string`.

For example:

```go
connector, err := dbsql.NewConnector(
  dbsql.WithAccessToken(os.Getenv("DATABRICKS_ACCESS_TOKEN")),
  dbsql.WithServerHostname(os.Getenv("DATABRICKS_HOST")),
  dbsql.WithPort(443),
  dbsql.WithHTTPPath(os.Getenv("DATABRICKS_HTTP_PATH")),
  dbsql.WithInitialNamespace("samples", "nyctaxi"),
  dbsql.WithMaxRows(100),
  dbsql.SessionParams(map[string]string{"timezone": "America/Sao_Paulo", "ansi_mode": "true", "query_tags": "team:analytics,project:reporting"}),
  dbsql.WithTimeout(time.Minute),
  dbsql.WithUserAgentEntry("example-user"),
)
```
