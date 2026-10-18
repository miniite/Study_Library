---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/data_factory_service_identity/04_User_assigned_managed_identity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-service-identity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed identity for Azure Data Factory - User-assigned managed identity

[← System-assigned managed identity](<03_System_assigned_managed_identity.md>) · [Related content →](<05_Related_content.md>) · section 4/5 of [Managed identity for Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about using managed identities in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-service-identity](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-service-identity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create, delete, manage user-assigned managed identities in Microsoft Entra ID. For more details refer to [Create, list, delete, or assign a role to a user-assigned managed identity using the Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/managed-identities-azure-resources/how-to-manage-ua-identity-portal). 

In order to use a user-assigned managed identity, you must first [create credentials](<../credentials.md>) in your service instance for the UAMI.
