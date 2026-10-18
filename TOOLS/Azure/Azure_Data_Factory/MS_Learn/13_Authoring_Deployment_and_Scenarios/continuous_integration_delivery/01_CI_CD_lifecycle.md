---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery/01_CI_CD_lifecycle"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous integration and delivery in Azure Data Factory - CI/CD lifecycle

[← overview](<_index.md>) · [Best practices for CI/CD →](<02_Best_practices_for_CI_CD.md>) · section 1/4 of [Continuous integration and delivery in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use continuous integration and delivery to move Azure Data Factory pipelines from one environment (development, test, production) to another.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Note**
> For more information, see [Continuous deployment improvements](<../continuous_integration_delivery_improvements/02_Continuous_deployment_improvements.md#continuous-deployment-improvements>).

The following overview shows the CI/CD lifecycle in an Azure data factory that's configured with Azure Repos Git. For more information on how to configure a Git repository, see [Source control in Azure Data Factory](<../source_control/_index.md>).

1. A development data factory is created and configured with Azure Repos Git. All developers should have permission to author Data Factory resources like pipelines and datasets.

1. A developer [creates a feature branch](<../source_control/05_Version_control.md#creating-feature-branches>) to make a change. Signed commits aren't supported in data factory. They debug their pipeline runs with their most recent changes. For more information on how to debug a pipeline run, see [Iterative development and debugging with Azure Data Factory](<../iterative_development_debugging.md>). 

1. After a developer is satisfied with their changes, they create a pull request from their feature branch to the main or collaboration branch to get their changes reviewed by peers.

1. After a pull request is approved and changes are merged in the main branch, the changes get published to the development factory.

1. When the team is ready to deploy the changes to a test or UAT (User Acceptance Testing) factory, the team goes to their Azure Pipelines release and deploys the desired version of the development factory to UAT. This deployment takes place as part of an Azure Pipelines task and uses Resource Manager template parameters to apply the appropriate configuration.

1. After the changes have been verified in the test factory, deploy to the production factory by using the next task of the pipelines release.

> **Note**
> Only the development factory is associated with a git repository. The test and production factories shouldn't have a git repository associated with them and should only be updated via an Azure DevOps pipeline or via a Resource Management template.

The following image highlights the different steps of this lifecycle.

![Diagram of continuous integration with Azure Pipelines.](<../../_media/continuous_integration_image12_30751e.png>)
