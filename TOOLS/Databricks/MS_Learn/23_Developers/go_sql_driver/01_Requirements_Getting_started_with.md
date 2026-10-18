---
id: "TOOLS/Databricks/MS_Learn/23_Developers/go_sql_driver/01_Requirements_Getting_started_with"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Go - Requirements + Getting started with the Databricks SQL Driver for Go

[← overview](<_index.md>) · [Connect with a DSN connection string →](<02_Connect_with_a_DSN_connection_stri.md>) · section 1/8 of [Databricks SQL Driver for Go](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Demonstrates how to use the Databricks SQL Driver for Go, a Go library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- A development machine running Go, version 1.20 or above. To print the installed version of Go, run the command `go version`. [Download and install Go](https://go.dev/doc/install).
- An existing [cluster](<../../18_Compute/configure/_index.md>) or [SQL warehouse](<../../18_Compute/sql_warehouse.md>).
- The **Server Hostname**, **Port**, and **HTTP Path** values for the existing cluster or SQL warehouse.
  - [Get these values for a cluster](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
  - [Get these values for a SQL warehouse](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).

1. On your development machine with Go 1.20 or above already [installed](https://go.dev/doc/install) and an existing Go code project already [created](https://go.dev/doc/code), create a `go.mod` file to track your Go code's dependencies by running the `go mod init` command, for example:

   ```bash
   go mod init sample
   ```
2. Take a dependency on the Databricks SQL Driver for Go package by running the `go mod edit -require` command, replacing `v1.5.2` with the latest version of the Databricks SQL Driver for Go package as listed in the [Releases](https://github.com/databricks/databricks-sql-go/releases):

   ```bash
   go mod edit -require github.com/databricks/databricks-sql-go@v1.5.2
   ```

   Your `go.mod` file should now look like this:

   ```go
   module sample

   go 1.20

   require github.com/databricks/databricks-sql-go v1.5.2
   ```
3. In your project, create a Go code file that imports the Databricks SQL Driver for Go. The following example, in a file named `main.go` with the following contents, lists all the clusters in your Azure Databricks workspace:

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
4. Add any missing module dependencies by running the `go mod tidy` command:

   ```bash
   go mod tidy
   ```

   Note

   If you get the error `go: warning: "all" matched no packages`, you forgot to add a Go code file that imports the Databricks SQL Driver for Go.
5. Make copies of all packages needed to support builds and tests of packages in your `main` module, by running the `go mod vendor` command:

   ```bash
   go mod vendor
   ```
6. Modify your code as needed to set the `DATABRICKS_DSN` environment variable for Azure Databricks [authentication](#authentication). See also [Connect with a DSN connection string](#dsn-connect-string).
7. Run your Go code file, assuming a file named `main.go`, by running the `go run` command:

   ```bash
   go run main.go
   ```
8. If no errors are returned, you have successfully authenticated the Databricks SQL Driver for Go with your Azure Databricks workspace and connected to your running Azure Databricks cluster or SQL warehouse in that workspace.
