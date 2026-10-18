---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery/02_Best_practices_for_CI_CD"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous integration and delivery in Azure Data Factory - Best practices for CI/CD

[← CI/CD lifecycle](<01_CI_CD_lifecycle.md>) · [Unsupported features →](<03_Unsupported_features.md>) · section 2/4 of [Continuous integration and delivery in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use continuous integration and delivery to move Azure Data Factory pipelines from one environment (development, test, production) to another.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you're using Git integration with your data factory and have a CI/CD pipeline that moves your changes from development into test and then to production, we recommend these best practices:

- **Git integration**. Configure only your development data factory with Git integration. Changes to test and production are deployed via CI/CD and don't need Git integration.

- **Pre- and post-deployment script**. Before the Resource Manager deployment step in CI/CD, you need to complete certain tasks, like stopping and restarting triggers and performing cleanup. We recommend that you use PowerShell scripts before and after the deployment task. For more information, see [Update active triggers](<../continuous_integration_delivery_automate_azur/03_Updating_active_triggers.md#updating-active-triggers>). The data factory team has [provided a script](<../continuous_integration_delivery_sample_script.md>) to use located at the bottom of this page.

    > **Note**
    > Use the [PrePostDeploymentScript.Ver2.ps1](https://github.com/Azure/Azure-DataFactory/blob/main/SamplesV2/ContinuousIntegrationAndDelivery/PrePostDeploymentScript.Ver2.ps1) if you would like to turn off/ on only the triggers that have been modified instead of turning all triggers off/ on during CI/CD.

    >**Warning**
    >Make sure to use **PowerShell Core** in ADO task to run the script.

    >**Warning**
    >If you don't use the latest versions of PowerShell and Data Factory module, you might run into deserialization errors while running the commands. 

- **Integration runtimes and sharing**. Integration runtimes don't change often and are similar across all stages in your CI/CD. So Data Factory expects you to have the same name, type, and subtype of integration runtime across all stages of CI/CD. If you want to share integration runtimes across all stages, consider using a ternary factory just to contain the shared integration runtimes. You can use this shared factory in all of your environments as a linked integration runtime type.

  >[!Note]
  >The integration runtime sharing is only available for self-hosted integration runtimes. Azure-SSIS integration runtimes don't support sharing.

- **Managed private endpoint deployment**. If a private endpoint already exists in a factory and you try to deploy an ARM template that contains a private endpoint with the same name but with modified properties, the deployment will fail. In other words, you can successfully deploy a private endpoint as long as it has the same properties as the one that already exists in the factory. If any property is different between environments, you can override it by parameterizing that property and providing the respective value during deployment.

- **Key Vault**. When you use linked services whose connection information is stored in Azure Key Vault, keep separate key vaults for different environments. You can also configure separate permission levels for each key vault. For example, you might not want your team members to have permissions to production secrets. If you follow this approach, keep the same secret names across all stages. If you keep the same secret names, you don't need to parameterize each connection string across CI/CD environments because the only thing that changes is the key vault name, which is a separate parameter.

- **Resource naming**. Due to ARM template constraints, issues in deployment might arise if your resources contain spaces in the name. The Azure Data Factory team recommends using '_' or '-' characters instead of spaces for resources. For example, 'Pipeline_1' is a preferable name over 'Pipeline 1'.

- **Altering repository**. Azure Data Factory (ADF) manages Git repository content automatically. Altering or adding manually unrelated files or folders into anywhere in ADF Git repository data folder could cause resource loading errors. For example, the presence of *.bak* files can cause ADF CI/CD error, so remove them for ADF to load.

- **Exposure control and feature flags**.  When working in a team, there are instances where you might merge changes, but don't want them to run in elevated environments such as production (PROD) and quality assurance (QA). To handle this scenario, the ADF team recommends [the DevOps concept of using feature flags](https://learn.microsoft.com/en-us/devops/operate/progressive-experimentation-feature-flags). In ADF, you can combine [global parameters](<../../06_Control_Flow_Parameters_and_Triggers/author_global_parameters.md>) and the [if condition activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_if_condition_activity/_index.md>) to hide sets of logic based upon these environment flags.

  To learn how to set up a feature flag, see the following video tutorial:

  >[!VIDEO https://learn-video.azurefd.net/vod/player?id=753e946c-f8e0-4a70-b352-2ed1aa296466]
