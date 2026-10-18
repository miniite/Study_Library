---
id: "TOOLS/Databricks/MS_Learn/23_Developers/go_sql_driver/07_Use_the_Statement_Execution_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Go - Use the Statement Execution API

[← Logging](<06_Logging.md>) · [Testing →](<08_Testing.md>) · section 7/8 of [Databricks SQL Driver for Go](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Demonstrates how to use the Databricks SQL Driver for Go, a Go library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SQL Driver for Go can connect using the [Statement Execution API](https://docs.databricks.com/api/statement-execution/v1/statement-execution), a REST-based execution path, instead of the default Thrift protocol. You must use this path to connect to [Lakehouse Real-Time](<../../18_Compute/real_time/_index.md>) compute.

The kernel backend compiles in under a build tag and links a prebuilt built-in binary. Requires the driver v1.15.0 or above, Go 1.25 or above, and a C toolchain (CGO) on a supported platform such as Linux (amd64/arm64/arm), Darwin (amd64/arm64), or Windows (amd64/arm64). On Windows, use a MinGW/GNU toolchain, for example, MSYS2 or mingw-w64.

```shell
go get github.com/databricks/databricks-sql-go@v1.15.0
```

Build with the `databricks_kernel` tag and `CGO_ENABLED=1`:

```shell
CGO_ENABLED=1 go build -tags databricks_kernel ./...
```

When you connect, pass `WithUseKernel(true)` (or set `useKernel=true` in the DSN):

```go
connector, err := dbsql.NewConnector(
  dbsql.WithServerHostname(host),
  dbsql.WithHTTPPath(httpPath),
  dbsql.WithAccessToken(token),
  dbsql.WithUseKernel(true),
)
if err != nil {
  panic(err)
}

db := sql.OpenDB(connector)
defer db.Close()
```

Note

This execution path is only used when you set `WithUseKernel(true)`. Otherwise, the driver behaves as in previous versions. Without the `databricks_kernel` build tag, `WithUseKernel(true)` returns a clear "kernel not compiled" error at connect—it never silently falls back to Thrift. Some operations are not yet supported on this path and raise a "not supported" error.
