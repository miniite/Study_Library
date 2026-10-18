---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_azure_cli"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create an Azure Data Factory using Azure CLI

**Learn page, split into 3 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli)

<!-- explainer:start -->
> **From Microsoft Learn** - This quickstart creates an Azure Data Factory, including a linked service, datasets, and a pipeline. You can run the pipeline to do a file copy action.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This quickstart describes how to use Azure CLI to create an Azure Data Factory. The pipeline you create in this data factory copies data from one folder to another folder in an Azure Blob Storage. For information on how to transform data using Azure Data Factory, see [Transform data in Azure Data Factory](<../../07_Mapping_Data_Flows_and_Transforms/transform_data/_index.md>).

For an introduction to the Azure Data Factory service, see [Introduction to Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>).

If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.

> **Note**
> To create Data Factory instances, the user account that you use to sign in to Azure must be a member of the contributor or owner role, or an administrator of the Azure subscription. For more information, see [Azure roles](<../quickstart_create_data_factory_powershell/01_Prerequisites.md#azure-roles>).

## Sections (read in order)

1. [Prepare a container and test file](<01_Prepare_a_container_and_test_file.md>)
2. [Create a linked service and datasets](<02_Create_a_linked_service_and_datase.md>)
3. [Create and run the pipeline](<03_Create_and_run_the_pipeline.md>)
