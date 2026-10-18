---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_go/02_Update_the_Databricks_SDK_for_Go"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Go - Update the Databricks SDK for Go

[← Requirements + Get started with the Databricks SDK for Go](<01_Requirements_Get_started_with_the.md>) · [Authenticate the Databricks SDK for Go with your Azure Databricks account or workspace →](<03_Authenticate_the_Databricks_SDK_fo.md>) · section 2/5 of [Databricks SDK for Go](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to use the Databricks SDK for Go to automate Azure Databricks operations using Go.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-go); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To update your Go project to use one of the Databricks SDK for Go packages as listed in the [CHANGELOG](https://github.com/databricks/databricks-sdk-go/blob/main/CHANGELOG.md), do the following:

1. Run the `go get` command from the root of your project, specifying the `-u` flag to do an update, and providing the name and target version number of the Databricks SDK for Go package. For example, to update to version `0.12.0`, run the following command:

   ```bash
   go get -u github.com/databricks/databricks-sdk-go@v0.12.0
   ```
2. Add and update any missing and outdated module dependencies by running the `go mod tidy` command:

   ```go
   go mod tidy
   ```
3. Grab copies of all new and updated packages needed to support builds and tests of packages in your `main` module, by running the `go mod vendor` command:

   ```go
   go mod vendor
   ```
