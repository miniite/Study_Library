---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/02_Create_an_application_in_Microsoft"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-dot-net"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create a data factory and pipeline using .NET SDK - Create an application in Microsoft Entra ID

[← Prerequisites](<01_Prerequisites.md>) · [Create a data factory →](<03_Create_a_data_factory.md>) · section 2/9 of [Quickstart: Create a data factory and pipeline using .NET SDK](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Create an Azure Data Factory and pipeline using .NET SDK to copy data from one location in Azure Blob storage to another location.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-dot-net](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-dot-net); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

From the sections in *How to: Use the portal to create a Microsoft Entra application and service principal that can access resources*, follow the instructions to do these tasks:

1. In [Create a Microsoft Entra application](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/howto-create-service-principal-portal#register-an-application-with-azure-ad-and-create-a-service-principal), create an application that represents the .NET application you're creating in this tutorial. For the sign-on URL, you can provide a dummy URL as shown in the article (`https://contoso.org/exampleapp`).
2. In [Get values for signing in](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/howto-create-service-principal-portal#sign-in-to-the-application), get the **application ID** and **tenant ID**, and note down these values that you use later in this tutorial. 
3. In [Certificates and secrets](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/howto-create-service-principal-portal#set-up-authentication), get the **authentication key**, and note down this value that you use later in this tutorial.
4. In [Assign the application to a role](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/howto-create-service-principal-portal#assign-a-role-to-the-application), assign the application to the **Contributor** role at the subscription level so that the application can create data factories in the subscription.

## Create a Visual Studio project

Next, create a C# .NET console application in Visual Studio:

1. Launch **Visual Studio**.
2. In the Start window, select **Create a new project** > **Console App (.NET Framework)**. .NET version 4.5.2 or above is required.
3. In **Project name**, enter **ADFv2QuickStart**.
4. Select **Create** to create the project.

## Install NuGet packages

1. Select **Tools** > **NuGet Package Manager** > **Package Manager Console**.
2. In the **Package Manager Console** pane, run the following commands to install packages. For more information, see the [Azure.ResourceManager.DataFactory](https://www.nuget.org/packages/Azure.ResourceManager.DataFactory/) NuGet package.

    ```powershell
    Install-Package Azure.ResourceManager.DataFactory -IncludePrerelease
    Install-Package Azure.Identity 
    ```
