---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/source_control"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/source-control"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Source control in Azure Data Factory

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/source-control)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure source control in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/source-control](https://learn.microsoft.com/en-us/azure/data-factory/source-control); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

By default, the Azure Data Factory user interface experience (UX) authors directly against the data factory service. This experience has the following limitations:

- The Data Factory service doesn't include a repository for storing the JSON entities for your changes. The only way to save changes is via the **Publish All** button and all changes are published directly to the data factory service.
- The Data Factory service isn't optimized for collaboration and version control.
- The Azure Resource Manager (ARM) template required to deploy Data Factory itself isn't included.

To provide a better authoring experience, Azure Data Factory allows you to configure a Git repository with either Azure Repos or GitHub. Git is a version control system that allows for easier change tracking and collaboration. This article outlines how to configure and work in a Git repository along with highlighting best practices and a troubleshooting guide.

You can also reference [Continuous integration and delivery (CI/CD) in Azure Data Factory](<../continuous_integration_delivery/_index.md>) to learn more about the larger CI/CD pattern, of which source control is a critical aspect.

> **Note**
> GitHub public support is now available on Azure Gov and Microsoft Azure operated by 21Vianet. For more information, see the [announcement blog](https://techcommunity.microsoft.com/t5/azure-data-factory/cicd-improvements-with-github-support-in-azure-government-and/ba-p/2686918).

To learn more about how Azure Data Factory integrates with Git, view the 15-minute tutorial video below:

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=cea58440-722d-4e48-ae44-2f86c4eba0c4]

## Sections (read in order)

1. [Advantages of Git integration](<01_Advantages_of_Git_integration.md>)
2. [Connect to a Git repository](<02_Connect_to_a_Git_repository.md>)
3. [Author with Azure Repos Git integration](<03_Author_with_Azure_Repos_Git_integr.md>)
4. [Author with GitHub integration](<04_Author_with_GitHub_integration.md>)
5. [Version control](<05_Version_control.md>)
6. [Best practices for Git integration](<06_Best_practices_for_Git_integration.md>)
7. [Troubleshooting Git integration](<07_Troubleshooting_Git_integration.md>)
8. [Switch to a different Git repository](<08_Switch_to_a_different_Git_reposito.md>)
