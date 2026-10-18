---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_maven_intellij/01_Prerequisites_Install_plugin_and_s"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first Java function in Azure using IntelliJ - Prerequisites + Install plugin and sign in

[← overview](<_index.md>) · [Run the project locally →](<02_Run_the_project_locally.md>) · section 1/6 of [Create your first Java function in Azure using IntelliJ](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use IntelliJ to create an HTTP-triggered Java function and then run it in a serverless environment in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- An [Azure supported Java Development Kit (JDK)](https://learn.microsoft.com/en-us/azure/developer/java/fundamentals/java-support-on-azure), version 8, 11, 17 or 21. (Java 21 is currently supported on Linux only)
- An [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) Ultimate Edition or Community Edition installed
- [Maven 3.5.0+](https://maven.apache.org/download.cgi)
- Latest [Function Core Tools](https://github.com/Azure/azure-functions-core-tools)

To install the Azure Toolkit for IntelliJ and then sign in, follow these steps:

1. In IntelliJ IDEA's **Settings/Preferences** dialog (Ctrl+Alt+S), select **Plugins**. Then, find the **Azure Toolkit for IntelliJ** in the **Marketplace** and select **Install**. After it's installed, select **Restart** to activate the plugin.

   ![Azure Toolkit for IntelliJ plugin in Marketplace.](<../../_media/marketplace_b1ff3f.png>)

2. To sign in to your Azure account, open the **Azure Explorer** sidebar, and then select the **Azure Sign In** icon in the bar on top (or from the IDEA menu, select **Tools > Azure > Azure Sign in**).

   ![The IntelliJ Azure Sign In command.](<../../_media/intellij_azure_login_ae90e1.png>)

3. In the **Azure Sign In** window, select **OAuth 2.0**, and then select **Sign in**. For other sign-in options, see [Sign-in instructions for the Azure Toolkit for IntelliJ](https://learn.microsoft.com/en-us/azure/developer/java/toolkit-for-intellij/sign-in-instructions).

   ![The Azure Sign In window with device login selected.](<../../_media/intellij_azure_login_popup_f9a10c.png>)

4. In the browser, sign in with your account and then go back to IntelliJ. In the **Select Subscriptions** dialog box, select the subscriptions that you want to use, then select **Select**.

   ![The Select Subscriptions dialog box.](<../../_media/intellij_azure_login_selectsubs_9d8746.png>)

## Create your local project

To use Azure Toolkit for IntelliJ to create a local Azure Functions project, follow these steps:

1. Open IntelliJ IDEA's **Welcome** dialog, select **New Project** to open a new project wizard, then select **Azure Functions**.

   ![Create function project.](<../../_media/create_functions_project_dc0f8f.png>)

1. Select **Http Trigger**, then select **Next** and follow the wizard to go through all the configurations in the following pages. Confirm your project location, then select **Finish**. IntelliJ IDEA then opens your new project.

   ![Create function project finish.](<../../_media/create_functions_project_finish_e07451.png>)
