---
id: "TOOLS/Databricks/MS_Learn/23_Developers/go_sql_driver"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Go

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver)

<!-- explainer:start -->
> **From Microsoft Learn** - Demonstrates how to use the Databricks SQL Driver for Go, a Go library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [Databricks SQL Driver for Go](https://github.com/databricks/databricks-sql-go) is a [Go](https://go.dev/) library that allows you to use Go code to run SQL commands on Azure Databricks compute resources. This article supplements the Databricks SQL Driver for Go [README](https://github.com/databricks/databricks-sql-go/blob/main/README.md), [API reference](https://pkg.go.dev/github.com/databricks/databricks-sql-go), and [examples](https://github.com/databricks/databricks-sql-go/tree/main/examples).

## Sections (read in order)

1. [Requirements + Getting started with the Databricks SQL Driver for Go](<01_Requirements_Getting_started_with.md>)
2. [Connect with a DSN connection string](<02_Connect_with_a_DSN_connection_stri.md>)
3. [Connect with the `NewConnector` function](<03_Connect_with_the_NewConnector_func.md>)
4. [Authentication](<04_Authentication.md>)
5. [Query data](<05_Query_data.md>)
6. [Logging](<06_Logging.md>)
7. [Use the Statement Execution API](<07_Use_the_Statement_Execution_API.md>)
8. [Testing](<08_Testing.md>)
