---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/enable_aad_authentication_azure_ssis_ir/04_Run_SSIS_packages_using_Microsoft"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Microsoft Entra authentication for Azure-SSIS integration runtime - Run SSIS packages using Microsoft Entra authentication with the specified system/user-assigned managed identity for your ADF

[← Provision Azure-SSIS IR with PowerShell](<03_Provision_Azure_SSIS_IR_with_Power.md>) · [overview ↑](<_index.md>) · section 4/4 of [Enable Microsoft Entra authentication for Azure-SSIS integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - This article describes how to enable Microsoft Entra authentication with the specified system/user-assigned managed identity for Azure Data Factory to create Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir](https://learn.microsoft.com/en-us/azure/data-factory/enable-aad-authentication-azure-ssis-ir); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you run SSIS packages on Azure-SSIS IR, you can use Microsoft Entra authentication with the specified system/user-assigned managed identity for your ADF to connect to various Azure resources. Currently we support Microsoft Entra authentication with the specified system/user-assigned managed identity for your ADF on the following connection managers.

- [OLEDB Connection Manager](https://learn.microsoft.com/en-us/sql/integration-services/connection-manager/ole-db-connection-manager#managed-identities-for-azure-resources-authentication)

- [ADO.NET Connection Manager](https://learn.microsoft.com/en-us/sql/integration-services/connection-manager/ado-net-connection-manager#managed-identities-for-azure-resources-authentication)

- [Azure Storage Connection Manager](https://learn.microsoft.com/en-us/sql/integration-services/connection-manager/azure-storage-connection-manager#managed-identities-for-azure-resources-authentication)
