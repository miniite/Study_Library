---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_resource_manag/02_Deploy_the_template"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-resource-manager-template"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create an Azure Data Factory using ARM template - Deploy the template

[← Prerequisites + Review template](<01_Prerequisites_Review_template.md>) · [Review deployed resources →](<03_Review_deployed_resources.md>) · section 2/4 of [Quickstart: Create an Azure Data Factory using ARM template](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Create a sample Azure Data Factory pipeline using an Azure Resource Manager template (ARM template).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-resource-manager-template](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-resource-manager-template); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Select the following image to sign in to Azure and open a template. The template creates an Azure Data Factory account, a storage account, and a blob container.

    

2. Select or enter the following values.

    ![Deploy ADF ARM template](<../../_media/data_factory_deploy_arm_template_355238.png>)

    Unless it's specified, use the default values to create the Azure Data Factory resources:

    - **Subscription**: Select an Azure subscription.
    - **Resource group**: Select **Create new**, enter a unique name for the resource group, and then select **OK**.
    - **Region**: Select a location.  For example, *East US*.
    - **Data Factory Name**: Use  default value.
    - **Location**: Use default value.
    - **Storage Account Name**: Use default value.
    - **Blob Container**: Use default value.
