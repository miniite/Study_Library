---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/self_hosted_integration_runtime_proxy_ssis/02_Prepare_the_Azure_Blob_Storage_lin"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-proxy-ssis"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a self-hosted IR as a proxy for an Azure-SSIS IR - Prepare the Azure Blob Storage linked service for staging

[← Prepare the self-hosted IR](<01_Prepare_the_self_hosted_IR.md>) · [Configure an Azure-SSIS IR with your self-hosted IR as a proxy →](<03_Configure_an_Azure_SSIS_IR_with_yo.md>) · section 2/7 of [Configure a self-hosted IR as a proxy for an Azure-SSIS IR](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to configure a self-hosted integration runtime as a proxy for an Azure-SSIS Integration Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-proxy-ssis](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-proxy-ssis); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you haven't already done so, create an Azure Blob Storage linked service in the same data factory where your Azure-SSIS IR is set up. To do so, see [Create an Azure Data Factory linked service](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal#create-a-linked-service). Be sure to do the following:
- For **Data Store**, select **Azure Blob Storage**.  
- For **Connect via integration runtime**, select **AutoResolveIntegrationRuntime** (not your self-hosted IR), so we can ignore it and use your Azure-SSIS IR instead to fetch access credentials for your Azure Blob Storage.
- For **Authentication method**, select **Account key**, **SAS URI**, **Service Principal**, **Managed Identity**, or **User-Assigned Managed Identity**.  

>**Tip**
>If your data factory instance is Git-enabled, a linked service without key authentication will not be immediately published, which means you cannot save the integration runtime that depends on the linked service in your feature-branch. Authenticating with account key or SAS URI will immediately publish the linked service.

>**Tip**
>If you select the **Service Principal** method, grant your service principal at least a *Storage Blob Data Contributor* role. For more information, see [Azure Blob Storage connector](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/03_Linked_service_properties.md#linked-service-properties>). If you select the **Managed Identity**/**User-Assigned Managed Identity** method, grant the specified system/user-assigned managed identity for your ADF a proper role to access Azure Blob Storage. For more information, see [Access Azure Blob Storage using Microsoft Entra authentication with the specified system/user-assigned managed identity for your ADF](https://learn.microsoft.com/en-us/sql/integration-services/connection-manager/azure-storage-connection-manager#managed-identities-for-azure-resources-authentication).

![Prepare the Azure Blob storage-linked service for staging](<../../_media/shir_azure_blob_storage_linked_service_a87065.png>)
