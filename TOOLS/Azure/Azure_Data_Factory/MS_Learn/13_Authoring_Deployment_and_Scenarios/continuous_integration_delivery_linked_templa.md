---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery_linked_templa"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-linked-templates"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Linked Resource Manager templates with CI/CD

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-linked-templates)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use linked Resource Manager templates with continuous integration and delivery in Azure Data Factory pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-linked-templates](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-linked-templates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

If you've set up continuous integration and delivery (CI/CD) for your data factories, you might exceed the Azure Resource Manager template limits as your factory grows bigger. For example, one limit is the maximum number of resources in a Resource Manager template. To accommodate large factories while generating the full Resource Manager template for a factory, Data Factory now generates linked Resource Manager templates. With this feature, the entire factory payload is broken down into several files so that you aren't constrained by the limits.

## Finding the linked templates

If you've configured Git, the linked templates are generated and saved alongside the full Resource Manager templates in the adf_publish branch in a new folder called linkedTemplates:

![Linked Resource Manager templates folder](<../_media/linked_resource_manager_templates_ad9cf6.png>)

The linked Resource Manager templates usually consist of a base template and a set of child templates that are linked to the base. The parent template is called ArmTemplate_master.json, and child templates are named with the pattern ArmTemplate_0.json, ArmTemplate_1.json, and so on. 

## Using linked templates
To use linked templates instead of the full Resource Manager template, update your CI/CD task to point to ArmTemplate_master.json instead of ArmTemplateForFactory.json (the full Resource Manager template). Resource Manager also requires that you upload the linked templates into a storage account so Azure can access them during deployment. For more info, see [Deploying linked Resource Manager templates with VSTS](https://learn.microsoft.com/en-us/archive/blogs/najib/deploying-linked-arm-templates-with-vsts).

Since this is a Linked Template, the ARM deployment task requires the storage account URL and SAS token. The SAS token is needed even if the Service Principle has access to the blog since Linked Templates deploy inside Azure without context of the user. To achieve this, the Linked Template produced by the CI/CD steps require the following parameters `containerURI` and `containerSasToken`. It's recommended that you pass the SAS token in as a secret either as a secure variable or from a service like Azure Key Vault.

Remember to add the Data Factory scripts in your CI/CD pipeline before and after the deployment task.

If you don't have Git configured, you can access the linked templates via **Export ARM Template** in the **ARM Template** list.

When deploying your resources, you specify that the deployment is either an incremental update or a complete update. The difference between these two modes is how Resource Manager handles existing resources in the resource group that aren't in the template. Review [Deployment Modes](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/templates/deployment-modes).

## Considerations for shared self-hosted integration runtimes

> **Warning**
> When deploying linked ARM templates to an environment that uses a **linked (shared) self-hosted integration runtime**, the Resource Manager deployment will overwrite the linked IR configuration with a plain self-hosted IR definition that has no registered nodes. This causes the IR to become **Unavailable**, breaking all linked services that depend on it.
> This happens because the linked ARM templates generated during publish always export integration runtimes as standalone `Microsoft.DataFactory/factories/integrationRuntimes` resources, with no awareness of linked IR relationships in target environments.

To prevent this, add a step in your CI/CD pipeline to remove IR resource definitions from the linked template files **before** the Resource Manager deployment step. If the target environment uses a different IR name than the source factory, add a rename step after the removal. The shared IR in the target environment remains intact and all linked services continue to resolve correctly after deployment.

## Related content

- [Continuous integration and delivery overview](<continuous_integration_delivery/_index.md>)
- [Automate continuous integration using Azure Pipelines releases](<continuous_integration_delivery_automate_azur/_index.md>)
- [Manually promote a Resource Manager template to each environment](<continuous_integration_delivery_manual_promot.md>)
- [Use custom parameters with a Resource Manager template](<continuous_integration_delivery_resource_mana/_index.md>)
- [Using a hotfix production environment](<continuous_integration_delivery_hotfix_enviro.md>)
- [Sample pre- and post-deployment script](<continuous_integration_delivery_sample_script.md>)
