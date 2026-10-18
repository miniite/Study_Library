---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/firewall_support"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable firewall support for your workspace storage account

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable firewall support for your Azure workspace storage account to limit access to authorized resources and networks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support](https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each Azure Databricks workspace has an associated Azure storage account in a managed resource group known as the *workspace storage account*. This account contains workspace system data (job output, system settings, and logs), the Databricks File System root, and in some cases a Unity Catalog workspace catalog. You can limit access to your workspace storage account to authorized resources and networks only, using the Azure CLI or PowerShell.

## Sections (read in order)

1. [What is firewall support for your workspace storage account?](<01_What_is_firewall_support_for_your.md>)
2. [Requirements](<02_Requirements.md>)
3. [Connect services outside Azure Databricks to the storage account](<03_Connect_services_outside_Azure_Dat.md>)
4. [Connections from serverless compute](<04_Connections_from_serverless_comput.md>)
5. [Enable storage firewall support using the Azure CLI](<05_Enable_storage_firewall_support_us.md>)
6. [Enable storage firewall support using PowerShell](<06_Enable_storage_firewall_support_us.md>)
