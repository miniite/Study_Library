---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery_automate_azur/01_Requirements_Set_up_an_Azure_Pipel"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-automate-azure-pipelines"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate continuous integration using Azure Pipelines releases - Requirements + Set up an Azure Pipelines release

[← overview](<_index.md>) · [Get secrets from Azure Key Vault →](<02_Get_secrets_from_Azure_Key_Vault.md>) · section 1/3 of [Automate continuous integration using Azure Pipelines releases](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to automate continuous integration in Azure Data Factory with Azure Pipelines pipelines releases.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-automate-azure-pipelines](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-automate-azure-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

-   An Azure subscription linked to Azure DevOps Server (formerly Visual Studio Team Foundation Server) or Azure Repos that uses the [Azure Resource Manager service endpoint](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/service-endpoints#sep-azure-resource-manager).

-   A data factory configured with Azure Repos Git integration.

-   An [Azure key vault](https://azure.microsoft.com/services/key-vault/) that contains the secrets for each environment.

1.  In [Azure DevOps](https://dev.azure.com/), open the project that's configured with your data factory.

1.  On the left side of the page, select **Pipelines**, and then select **Releases**.

    ![Select Pipelines, Releases](<../../_media/continuous_integration_image6_25edaa.png>)

1.  Select **New pipeline**, or, if you have existing pipelines, select **New** and then **New release pipeline**.

1.  Select the **Empty job** template.

    ![Select Empty job](<../../_media/continuous_integration_image13_ad6e7d.png>)

1.  In the **Stage name** box, enter the name of your environment.

1.  Select **Add artifact**, and then select the git repository configured with your development data factory. Select the [publish branch](<../source_control/05_Version_control.md#configure-publishing-settings>) of the repository for the **Default branch**. By default, this publish branch is `adf_publish`. For the **Default version**, select **Latest from default branch**.

    ![Add an artifact](<../../_media/continuous_integration_image7_b7b800.png>)

1.  Add an Azure Resource Manager Deployment task:

    1. In the stage view, select **View stage tasks**.

       ![Stage view](<../../_media/continuous_integration_image14_241f83.png>)

    1. Create a new task. Search for **ARM Template Deployment**, and then select **Add**.

    1. In the Deployment task, select the subscription, resource group, and location for the target data factory. Provide credentials if necessary.

    1. In the **Action** list, select **Create or update resource group**.

    1. Select the ellipsis button (**…**) next to the **Template** box. Browse for the Azure Resource Manager template that is generated in your publish branch of the configured git repository. Look for the file `ARMTemplateForFactory.json` in the &lt;FactoryName&gt; folder of the adf_publish branch. For more details about using linked ARM templates, see [Deploying linked ARM templates with VSTS](https://learn.microsoft.com/en-us/archive/blogs/najib/deploying-linked-arm-templates-with-vsts) and [Using linked templates](<../continuous_integration_delivery_linked_templa.md#using-linked-templates>).

    1. Select **…** next to the **Template parameters** box to choose the parameters file. Look for the file `ARMTemplateParametersForFactory.json` in the &gt;FactoryName&lt; folder of the adf_publish branch.

    1. Select **…** next to the **Override template parameters** box, and enter the desired parameter values for the target data factory. For credentials that come from Azure Key Vault, enter the secret's name between double quotation marks. For example, if the secret's name is cred1, enter **"$(cred1)"** for this value.

    1. Select **Incremental** for the **Deployment mode**.

       > **Warning**
       > In Complete deployment mode, resources that exist in the resource group but aren't specified in the new Resource Manager template will be **deleted**. For more information, please refer to [Azure Resource Manager Deployment Modes](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/templates/deployment-modes)

       ![Data Factory Prod Deployment](<../../_media/continuous_integration_image9_167d2e.png>)

1. Save the release pipeline.

1. To trigger a release, select **Create release**. To automate the creation of releases, see [Azure DevOps release triggers](https://learn.microsoft.com/en-us/azure/devops/pipelines/release/triggers)

   ![Select Create release](<../../_media/continuous_integration_image10_c1c6b3.png>)

> **Important**
> In CI/CD scenarios, the integration runtime (IR) type in different environments must be the same. For example, if you have a self-hosted IR in the development environment, the same IR must also be of type self-hosted in other environments, such as test and production. Similarly, if you're sharing integration runtimes across multiple stages, you have to configure the integration runtimes as linked self-hosted in all environments, such as development, test, and production.
