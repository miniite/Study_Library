---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/firewall_support/01_What_is_firewall_support_for_your"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable firewall support for your workspace storage account - What is firewall support for your workspace storage account?

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/6 of [Enable firewall support for your workspace storage account](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to enable firewall support for your Azure workspace storage account to limit access to authorized resources and networks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support](https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, your workspace storage account accepts authenticated connections from all networks. When you enable firewall support, Azure Databricks blocks public network access and restricts access to authorized resources only. You might want to configure this if your organization has Azure policies that require storage accounts to be private.

When firewall support is enabled, services outside Azure Databricks that need to access the workspace storage account must use private endpoints with Private Link. Azure Databricks serverless compute must use either service endpoints or private endpoints to access the workspace storage account.

Clients that download query results directly are also subject to these restrictions and must connect from an authorized network. This includes Cloud Fetch (used by ODBC and JDBC drivers) and the SQL Statement Execution API when you use the `EXTERNAL_LINKS` disposition, both of which require access to the workspace storage account. For the SQL Statement Execution API, see [Statement Execution API: Run SQL on warehouses](<../../23_Developers/sql_execution_tutorial/_index.md>).

Azure Databricks creates an [access connector](<../../06_Data_guides/azure_managed_identities/_index.md>) with an Azure managed identity to access the workspace storage account.
