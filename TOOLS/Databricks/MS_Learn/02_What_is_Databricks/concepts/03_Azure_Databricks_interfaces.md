---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/concepts/03_Azure_Databricks_interfaces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks components - Azure Databricks interfaces

[← Authentication and authorization](<02_Authentication_and_authorization.md>) · [Data management →](<04_Data_management.md>) · section 3/8 of [Azure Databricks components](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn fundamental Azure Databricks components such as workspaces, data objects, clusters, machine learning models, and access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts](https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes the interfaces for accessing your assets in Azure Databricks.

### UI

The Azure Databricks UI is a graphical interface for interacting with features, such as workspace folders and their contained objects, data objects, and computational resources.

### Genie One

Genie One is a simplified Azure Databricks interface designed for business users. It provides a single entry point to view AI/BI dashboards, ask data questions, and use Databricks Apps, without navigating technical workspace concepts. See [Use Genie One](<../../11_Genie/genie_one/_index.md>).

### REST API

The Databricks REST API provides endpoints for modifying or requesting information about Azure Databricks account and workspace objects. See [account reference](https://docs.databricks.com/api/account/introduction) and [workspace reference](https://docs.databricks.com/api/workspace/introduction).

### SQL REST API

The SQL REST API allows you to automate tasks on SQL objects. See [SQL API](https://docs.databricks.com/api/statement-execution/v1/statement-execution).

### CLI

The [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) is hosted on [GitHub](https://github.com/databricks/cli). The CLI is built on top of the Databricks REST API.
