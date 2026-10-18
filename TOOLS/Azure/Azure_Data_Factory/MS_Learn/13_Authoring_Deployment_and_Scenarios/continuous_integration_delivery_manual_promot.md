---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery_manual_promot"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-manual-promotion"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manually promote a Resource Manager template to each environment

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-manual-promotion)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manually promote a Resource Manager template to multiple environments with continuous integration and delivery in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-manual-promotion](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-manual-promotion); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Use the steps below to promote a Resource Manager template to each environment for continuous integration and delivery in Azure Data Factory.

## Steps to manually promote a template

1. Go to **Manage** hub in your data factory, and select **ARM template** in the "Source control" section. Under **ARM template** section, select **Export ARM template** to export the Resource Manager template for your data factory in the development environment.

   ![Export a Resource Manager template](<../_media/continuous_integration_image_1_c32811.png>)

1. In your test and production data factories, select **Import ARM Template**. This action takes you to the Azure portal, where you can import the exported template. Select **Build your own template in the editor** to open the Resource Manager template editor.

   ![Build your own template](<../_media/custom_deployment_build_your_own_templat_dca9d7.png>) 

1. Select **Load file**, and then select the generated Resource Manager template. This is the **ARMTemplateForFactory.json** file located in the .zip file exported in step 1.

   ![Edit template](<../_media/custom_deployment_edit_template_a5d83a.png>)

1. In the **Custom deployment** section, enter the target subscription, region, and other details required for the deployment. When you're done, select **Review + create** to deploy the Resource Manager template.

   ![Settings section](<../_media/continuous_integration_image5_9e9460.png>)

## Related content

- [Continuous integration and delivery overview](<continuous_integration_delivery/_index.md>)
- [Automate continuous integration using Azure Pipelines releases](<continuous_integration_delivery_automate_azur/_index.md>)
- [Use custom parameters with a Resource Manager template](<continuous_integration_delivery_resource_mana/_index.md>)
- [Linked Resource Manager templates](<continuous_integration_delivery_linked_templa.md>)
- [Using a hotfix production environment](<continuous_integration_delivery_hotfix_enviro.md>)
- [Sample pre- and post-deployment script](<continuous_integration_delivery_sample_script.md>)
