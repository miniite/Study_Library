---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/concepts/01_Accounts_and_workspaces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks components - Accounts and workspaces

[← overview](<_index.md>) · [Authentication and authorization →](<02_Authentication_and_authorization.md>) · section 1/8 of [Azure Databricks components](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn fundamental Azure Databricks components such as workspaces, data objects, clusters, machine learning models, and access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts](https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Databricks, a *workspace* is an Azure Databricks deployment in the cloud that functions as an environment for your team to access Databricks assets. Your organization can choose to have either multiple workspaces or just one, depending on its needs.

An Azure Databricks *account* represents a single entity that can include multiple workspaces. Accounts enabled for [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) can be used to manage users and their access to data centrally across all of the workspaces in the account.

## Billing: Databricks units (DBUs)

Azure Databricks bills based on Databricks units (DBUs), which are units of processing capability per hour based on VM instance type.

See the [Azure Databricks pricing page](https://databricks.com/product/azure-pricing).
