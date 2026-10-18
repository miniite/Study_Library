---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_go/01_Requirements_Get_started_with_the"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Go - Requirements + Get started with the Databricks SDK for Go

[← overview](<_index.md>) · [Update the Databricks SDK for Go →](<02_Update_the_Databricks_SDK_for_Go.md>) · section 1/5 of [Databricks SDK for Go](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use the Databricks SDK for Go to automate Azure Databricks operations using Go.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To use the Databricks SDK for Go, your development machine must have:

- [Go](https://go.dev/doc/install) installed.
- Azure Databricks [authentication](#authentication) configured.

1. On your development machine with Go already [installed](https://go.dev/doc/install), an existing Go code project already [created](https://go.dev/doc/code), and Azure Databricks [authentication](#authentication) configured, create a `go.mod` file to track your Go code's dependencies by running the `go mod init` command, for example:

   ```bash
   go mod init sample
   ```
2. Take a dependency on the Databricks SDK for Go package by running the `go mod edit -require` command, replacing `0.8.0` with the latest version of the Databricks SDK for Go package as listed in the [CHANGELOG](https://github.com/databricks/databricks-sdk-go/blob/main/CHANGELOG.md):

   ```bash
   go mod edit -require github.com/databricks/databricks-sdk-go@v0.8.0
   ```

   Your `go.mod` file should now look like this:

   ```go
   module sample

   go 1.18

   require github.com/databricks/databricks-sdk-go v0.8.0
   ```
3. Within your project, create a Go code file that imports the Databricks SDK for Go. The following example, in a file named `main.go` with the following contents, lists all the clusters in your Azure Databricks workspace:

   ```go
   package main

   import (
     "context"

     "github.com/databricks/databricks-sdk-go"
     "github.com/databricks/databricks-sdk-go/service/compute"
   )

   func main() {
     w := databricks.Must(databricks.NewWorkspaceClient())
     all, err := w.Clusters.ListAll(context.Background(), compute.ListClustersRequest{})
     if err != nil {
       panic(err)
     }
     for _, c := range all {
       println(c.ClusterName)
     }
   }
   ```
4. Add any missing module dependencies by running the `go mod tidy` command:

   ```bash
   go mod tidy
   ```

   Note

   If you get the error `go: warning: "all" matched no packages`, you forgot to add a Go code file that imports the Databricks SDK for Go.
5. Grab copies of all packages needed to support builds and tests of packages in your `main` module, by running the `go mod vendor` command:

   ```bash
   go mod vendor
   ```
6. Set up your development machine for Azure Databricks [authentication](#authentication).
7. Run your Go code file, assuming a file named `main.go`, by running the `go run` command:

   ```bash
   go run main.go
   ```

   Note

   By not setting `*databricks.Config` as an argument in the preceding call to `w := databricks.Must(databricks.NewWorkspaceClient())`, the Databricks SDK for Go uses its default process for trying to perform Azure Databricks authentication. To override this default behavior, see [Authenticate the Databricks SDK for Go with your Azure Databricks account or workspace](#authentication).
