---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery/03_Unsupported_features"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous integration and delivery in Azure Data Factory - Unsupported features

[← Best practices for CI/CD](<02_Best_practices_for_CI_CD.md>) · [Related content →](<04_Related_content.md>) · section 3/4 of [Continuous integration and delivery in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use continuous integration and delivery to move Azure Data Factory pipelines from one environment (development, test, production) to another.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- By design, Data Factory doesn't support cherry-picking commits or selective publishing of resources. Publishing includes all changes made in the data factory.

  - Data factory entities depend on each other. For example, triggers depend on pipelines, and pipelines depend on datasets and other pipelines. Selective publishing of a subset of resources could lead to unexpected behaviors and errors.
  - On rare occasions when you need selective publishing, consider using a hotfix. For more information, see [Hotfix production environment](<../continuous_integration_delivery_hotfix_enviro.md>).

- The Azure Data Factory team doesn't recommend assigning Azure RBAC controls to individual entities (for example, pipelines and datasets) in a data factory. For example, if a developer has access to a pipeline or a dataset, they should be able to access all pipelines or datasets in the data factory. If you feel that you need to implement many Azure roles within a data factory, consider deploying a second data factory.

- You can't publish from private branches.

- You can't currently host projects on Bitbucket.

- You can't currently export and import alerts and metrics as parameters. 

- Partial ARM templates in your publish branch are no longer supported as of November 1, 2021. If your project used this feature, switch to a supported mechanism for deployments by using ```ARMTemplateForFactory.json``` or ```linkedTemplates``` files.

    ![Diagram of 'PartialArmTemplates' folder.](<../../_media/partial_arm_templates_folder_dd1586.png>)
