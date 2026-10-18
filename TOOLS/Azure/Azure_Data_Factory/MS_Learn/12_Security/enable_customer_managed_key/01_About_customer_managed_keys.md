---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/enable_customer_managed_key/01_About_customer_managed_keys"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Encrypt Azure Data Factory with customer-managed keys - About customer-managed keys

[← overview](<_index.md>) · [Prerequisites - configure Azure Key Vault and generate keys →](<02_Prerequisites_configure_Azure_Key.md>) · section 1/4 of [Encrypt Azure Data Factory with customer-managed keys](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Enhance Data Factory security with Bring Your Own Key (BYOK)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key](https://learn.microsoft.com/en-us/azure/data-factory/enable-customer-managed-key); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following diagram shows how Data Factory uses Microsoft Entra ID and Azure Key Vault to make requests using the customer-managed key:

  ![Diagram showing how customer-managed keys work in Azure Data Factory.](<../../_media/encryption_customer_managed_keys_diagram_56ddf2.png>)

The following list explains the numbered steps in the diagram:

1. An Azure Key Vault admin grants permissions to encryption keys to the managed identity that's associated with the Data Factory
1. A Data Factory admin enables customer-managed key feature in the factory
1. Data Factory uses the managed identity that's associated with the factory to authenticate access to Azure Key Vault via Microsoft Entra ID
1. Data Factory wraps the factory encryption key with the customer key in Azure Key Vault
1. For read/write operations, Data Factory sends requests to Azure Key Vault to unwrap the account encryption key to perform encryption and decryption operations

There are two ways of adding Customer Managed Key encryption to data factories. One is during factory creation time in Azure portal, and the other is post factory creation, in Data Factory UI.
