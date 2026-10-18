---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/secure_your_azure_data_factory/02_Identity_and_access_management"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure your Azure Data Factory deployment - Identity and access management

[← Network security](<01_Network_security.md>) · [Data protection →](<03_Data_protection.md>) · section 2/6 of [Secure your Azure Data Factory deployment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to secure Azure Data Factory, with best practices for network security, identity and access management, data protection, logging, governance, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Identity and access management ensures that only authorized users and services can access your Azure Data Factory. Implementing strong identity practices helps to prevent unauthorized access and protect sensitive data.

- **Apply least-privilege access with Azure RBAC**: Use built-in roles such as Data Factory Contributor to assign the minimum permissions users and services need, and regularly review role assignments. For more information, see [Roles and permissions for Azure Data Factory](<../../04_Core_Concepts/concepts_roles_permissions.md>).
- **Use managed identities instead of stored credentials**: Authenticate Data Factory to Azure services such as Azure Key Vault and Azure SQL Database by using the factory's system-assigned or a user-assigned managed identity, eliminating the need to manage credentials. For more information, see [Managed identity for Data Factory](<../data_factory_service_identity/_index.md>).
- **Store secrets in Azure Key Vault**: Reference connection strings, secrets, and certificates from Azure Key Vault in your linked services so that you don't hard-code sensitive values in pipelines or datasets. For more information, see [Store credentials in Azure Key Vault](<../store_credentials_in_key_vault.md>).
