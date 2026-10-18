---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/secure_your_azure_data_factory/03_Data_protection"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure your Azure Data Factory deployment - Data protection

[← Identity and access management](<02_Identity_and_access_management.md>) · [Logging and monitoring →](<04_Logging_and_monitoring.md>) · section 3/6 of [Secure your Azure Data Factory deployment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to secure Azure Data Factory, with best practices for network security, identity and access management, data protection, logging, governance, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Implement robust data protection measures to safeguard sensitive information and comply with regulatory requirements. Azure Data Factory doesn't store the source or sink data it moves—only pipeline definitions, run metadata, and cached data—so you need to implement [network security](#network-security) and [identity and access management](#identity-and-access-management) to protect data in transit. However, you can use the following tools and practices to further protect your data:

- **Encrypt factory metadata with customer-managed keys**: By default, Data Factory encrypts data at rest, including entity definitions and cached data, with a Microsoft-managed key. For more control, enable customer-managed keys (CMK) with a key in Azure Key Vault. Enabling CMK requires a managed identity and a key vault with soft delete and purge protection enabled. For more information, see [Encrypt Azure Data Factory with customer-managed keys](<../enable_customer_managed_key/_index.md>).
- **Discover and classify sensitive data with Microsoft Purview**: Connect Data Factory to Microsoft Purview to discover and classify data your pipelines move, browse the data catalog, and track data lineage across your integration workflows. For more information, see [Connect Data Factory to Microsoft Purview](<../../11_Monitoring_Troubleshooting_and_Cost/connect_data_factory_to_azure_purview.md>).
