---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/04_Create_and_deploy_your_app_by_usin"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Create and deploy your app by using Maven

[← Deploy your code project](<03_Deploy_your_code_project.md>) · [Configure virtual network integration →](<05_Configure_virtual_network_integrat.md>) · section 4/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use Maven to create a Flex Consumption hosted function app and the required resources during deployment by modifying the `pom.xml` file.

1. Create a Java code project by completing the first part of one of these quickstart articles:

    - [Create an Azure Functions project from the command line](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)
    - [Create an Azure Functions project using Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)

1. In your Java code project, open the `pom.xml` file and make these changes to create your function app in the Flex Consumption plan:

    - Change the value of `<properties>.<azure.functions.maven.plugin.version>` to `1.34.0`.

    - In the `<plugin>.<configuration>` section for the `azure-functions-maven-plugin`, add or uncomment the `<pricingTier>` element as follows:

        ```xml
        <pricingTier>Flex Consumption</pricingTier>
        ```

1. (Optional) Customize the Flex Consumption plan in your Maven deployment by also including these elements in the `<plugin>.<configuration>` section:             .

    - `<instanceSize>` - sets the [instance memory](<../flex_consumption_plan/02_Instance_sizes.md#instance-sizes>) size for the function app. The default value is `2048`.
    - `<maximumInstances>` - sets the highest value for the maximum instances count of the function app.
    - `<alwaysReadyInstances>` - sets the [always ready instance counts](<../flex_consumption_plan/04_Always_ready_instances.md#always-ready-instances>) with child elements for HTTP trigger groups (`<http>`), Durable Functions groups (`<durable>`), and other specific triggers (`<my_function>`). When you set any instance count greater than zero, you pay for these instances whether your functions execute or not. For more information, see [Billing](<../flex_consumption_plan/08_Billing.md#billing>).

1. Before you can deploy, sign in to your Azure subscription by using the Azure CLI.

    ```azurecli
    az login
    ```

    The [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) command signs you into your Azure account.

1. Use the following command to deploy your code project to a new function app in Flex Consumption.

    ```console
    mvn azure-functions:deploy
    ```

    Maven uses settings in the `pom.xml` template to create your function app in a Flex Consumption plan in Azure, along with the other required resources. If these resources already exist, the code is deployed to your function app, overwriting any existing code.

## Create and deploy your Go app

Go function apps are supported only on the Flex Consumption plan. To create, run, and deploy a Go function app, see [Create a Go function from the command line](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>). For Go-specific project structure and deployment details, see the [Go developer reference](<../../04_Languages_and_Development/functions_reference_go/_index.md>).
