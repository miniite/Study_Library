---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/enable_customer_managed_key"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Encrypt Azure Data Factory with customer-managed keys

**Learn page, split into 4 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key)

<!-- explainer:start -->
> **From Microsoft Learn** - Enhance Data Factory security with Bring Your Own Key (BYOK)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key](https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Azure Data Factory encrypts data at rest, including entity definitions and any data cached while runs are in progress. By default, data is encrypted with a randomly generated Microsoft-managed key that is uniquely assigned to your data factory. For extra security guarantees, you can now enable Bring Your Own Key (BYOK) with customer-managed keys feature in Azure Data Factory. When you specify a customer-managed key (CMK), Data Factory uses __both__ the factory system key and the CMK to encrypt customer data. Missing either would result in Deny of Access to data and factory.

Azure Key Vault is required to store customer-managed keys. You can either create your own keys and store them in a key vault, or you can use the Azure Key Vault APIs to generate keys. Key vault and Data Factory must be in the same Microsoft Entra tenant and in the same region, but they may be in different subscriptions. For more information about Azure Key Vault, see [What is Azure Key Vault?](https://learn.microsoft.com/en-us/azure/key-vault/general/overview)

## Sections (read in order)

1. [About customer-managed keys](<01_About_customer_managed_keys.md>)
2. [Prerequisites - configure Azure Key Vault and generate keys](<02_Prerequisites_configure_Azure_Key.md>)
3. [Enable customer-managed keys](<03_Enable_customer_managed_keys.md>)
4. [Customer managed key and continuous integration and continuous deployment](<04_Customer_managed_key_and_continuou.md>)
