---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/source_control/02_Connect_to_a_Git_repository"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/source-control"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Source control in Azure Data Factory - Connect to a Git repository

[← Advantages of Git integration](<01_Advantages_of_Git_integration.md>) · [Author with Azure Repos Git integration →](<03_Author_with_Azure_Repos_Git_integr.md>) · section 2/8 of [Source control in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to configure source control in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/source-control](https://learn.microsoft.com/en-us/azure/data-factory/source-control); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are four different ways to connect a Git repository to your data factory for both Azure Repos and GitHub. After you connect to a Git repository, you can view and manage your configuration in the [management hub](<../author_management_hub.md>) under **Git configuration** in the **Source control** section.

### Configuration method 1: Home page

In the Azure Data Factory home page, select **Set up code repository** at the top.

![Configure a code repository from home page](<../../_media/set_up_code_repository_e26311.png>)

### Configuration method 2: Authoring canvas

In the Azure Data Factory UX authoring canvas, select the **Data Factory** drop-down menu, and then select **Set up code repository**.

![Configure the code repository settings from authoring](<../../_media/configure_repo_2_985661.png>)

### Configuration method 3: Management hub

Go to the management hub in the Azure Data Factory Studio. Select **Git configuration** in the **Source control** section. If you have no repository connected, select **Configure**.

![Configure the code repository settings from management hub](<../../_media/configure_repo_3_cc93a0.png>)

### Configuration method 4: During factory creation

When creating a new data factory in the Azure portal, you can configure Git repository information in the **Git configuration** tab.

> **Note**
> When configuring Git in the Azure portal, settings like project name and repo name have to be manually entered instead of being part of a dropdown.

![Configure the code repository settings from Azure portal](<../../_media/configure_repo_4_0d7f88.png>)
