---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_shared_self_hosted_integration_runtime/01_Create_a_shared_self_hosted_integr"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-shared-self-hosted-integration-runtime-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a shared self-hosted integration runtime in Azure Data Factory - Create a shared self-hosted integration runtime in Azure Data Factory + Create a shared self-hosted IR using Azure Data Factory UI

[← overview](<_index.md>) · [Create a shared self-hosted IR using Azure PowerShell →](<02_Create_a_shared_self_hosted_IR_usi.md>) · section 1/2 of [Create a shared self-hosted integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to create a shared self-hosted integration runtime in Azure Data Factory, so multiple data factories can access the integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-shared-self-hosted-integration-runtime-powershell](https://learn.microsoft.com/en-us/azure/data-factory/create-shared-self-hosted-integration-runtime-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Create a shared self-hosted integration runtime in Azure Data Factory

You can reuse an existing self-hosted integration runtime infrastructure that you already set up in a data factory. This reuse lets you create a linked self-hosted integration runtime in a different data factory by referencing an existing shared self-hosted IR.

To see an introduction and demonstration of this feature, watch the following 12-minute video:

> [!VIDEO https://learn.microsoft.com/Shows/Azure-Friday/Hybrid-data-movement-across-multiple-Azure-Data-Factories/player]

### Terminology

- **Shared IR**: An original self-hosted IR that runs on a physical infrastructure.  
- **Linked IR**: An IR that references another shared IR. The linked IR is a logical IR and uses the infrastructure of another shared self-hosted IR.

To create a shared self-hosted IR using Azure Data Factory UI, you can take following steps:

1. In the self-hosted IR to be shared, select **Grant permission to another Data factory** and in the "Integration runtime setup" page, select the Data factory in which you want to create the linked IR.
      
    ![Button for granting permission on the Sharing tab](<../../_media/grant_permissions_IR_sharing_0d87ae.png>)  
    
2. Note and copy the above "Resource ID" of the self-hosted IR to be shared.
         
3. In the data factory to which the permissions were granted, create a new self-hosted IR (linked) and enter the resource ID.
      
    ![Button for creating a self-hosted integration runtime](<../../_media/create_linkedir_1_14dc95.png>)
   
    ![Button for creating a linked self-hosted integration runtime](<../../_media/create_linkedir_2_6bd1e0.png>) 

    ![Boxes for name and resource ID](<../../_media/create_linkedir_3_12d8ca.png>)
