---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery_hotfix_enviro"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-hotfix-environment"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Using a hotfix production environment

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-hotfix-environment)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use a hotfix production environment with continuous integration and delivery in Azure Data Factory pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-hotfix-environment](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery-hotfix-environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

If you deploy a factory to production and realize there's a bug that needs to be fixed right away, but you can't deploy the current collaboration branch, you might need to deploy a hotfix. This approach is as known as quick-fix engineering or QFE.

## Steps to deploy a hotfix

Use the following steps to deploy a hotfix in your production and test environments.

1.    In Azure DevOps, go to the release that was deployed to production. Find the last commit that was deployed.

1.    From the commit message, get the commit ID of the collaboration branch.

1.    Create a new hotfix branch from that commit.

1.    Go to the Azure Data Factory Studio and switch to the hotfix branch.

1.    By using the Azure Data Factory Studio, fix the bug. Test your changes.

1.    After the fix is verified, select **Export ARM Template** to get the hotfix Resource Manager template.

1.    Manually check this build into the adf_publish branch.

1.    If you've configured your release pipeline to automatically trigger based on adf_publish check-ins, a new release will start automatically. Otherwise, manually queue a release.

1.    Deploy the hotfix release to the test and production factories. This release contains the previous production payload plus the fix that you made in step 5.

1.   Add the changes from the hotfix to the development branch so that later releases won't include the same bug.

## Video tutorial
See the video below an in-depth video tutorial on how to hot-fix your environments. 

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=b0bab151-85b7-4684-a184-ec5e6b972415]

## Related content

- [Automated publishing for continuous integration and delivery](<continuous_integration_delivery_improvements/_index.md>)
- [Continuous integration and delivery overview](<continuous_integration_delivery/_index.md>)
- [Automate continuous integration using Azure Pipelines releases](<continuous_integration_delivery_automate_azur/_index.md>)
- [Manually promote a Resource Manager template to each environment](<continuous_integration_delivery_manual_promot.md>)
- [Use custom parameters with a Resource Manager template](<continuous_integration_delivery_resource_mana/_index.md>)
- [Linked Resource Manager templates](<continuous_integration_delivery_linked_templa.md>)
- [Sample pre- and post-deployment script](<continuous_integration_delivery_sample_script.md>)
