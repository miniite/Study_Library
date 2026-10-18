---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/how_to_create_function_azure_cli/11_Update_the_pom_xml_file"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create a function in Azure from the command line - Update the pom.xml file

[← Deploy the function project to Azure](<10_Deploy_the_function_project_to_Azu.md>) · [Invoke the function on Azure →](<12_Invoke_the_function_on_Azure.md>) · section 11/12 of [Quickstart: Create a function in Azure from the command line](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/12)** - Learn how to use command line tools, such as Azure Functions Core Tools, to create a function code project, create Azure resources, and publish function code to run in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli](https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you successfully create your function app in Azure, update the pom.xml file so that Maven can deploy to your new app. Otherwise, Maven creates a new set of Azure resources during deployment.

1. In Azure Cloud Shell, use this [`az functionapp show`](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-show) command to get the deployment container URL and ID of the new user-assigned managed identity:

    ```azurecli
    az functionapp show --name <APP_NAME> --resource-group AzureFunctionsQuickstart-rg  \
        --query "{userAssignedIdentityResourceId: properties.functionAppConfig.deployment.storage.authentication.userAssignedIdentityResourceId, \
        containerUrl: properties.functionAppConfig.deployment.storage.value}"
    ```

    In this example, replace `<APP_NAME>` with the names of your function app. 

1. In the project root directory, open the pom.xml file in a text editor, locate the `properties` element, and update these specific property values:

    | Property name | Value |
    | ---- | ---- |
    |`java.version` | Use the same [supported language stack version](<../../04_Languages_and_Development/supported_languages/_index.md>) you verified locally, such as `17`. |
    |`azure.functions.maven.plugin.version`| `1.37.1` |
    |`azure.functions.java.library.version`| `3.1.0` |   
    |`functionAppName`| The name of your function app in Azure. | 

1. Find the `configuration` section of the `azure-functions-maven-plugin` and replace it with this XML fragment:

    ```xml
    <configuration>
        <appName>${functionAppName}</appName>
        <resourceGroup>AzureFunctionsQuickstart-rg</resourceGroup>
        <pricingTier>Flex Consumption</pricingTier>
        <region>....</region>
        <runtime>
            <os>linux</os>
            <javaVersion>${java.version}</javaVersion>
        </runtime>
        <deploymentStorageAccount>...</deploymentStorageAccount>
        <deploymentStorageResourceGroup>AzureFunctionsQuickstart-rg</deploymentStorageResourceGroup>
        <deploymentStorageContainer>...</deploymentStorageContainer>
        <storageAuthenticationMethod>UserAssignedIdentity</storageAuthenticationMethod>
        <userAssignedIdentityResourceId>...</userAssignedIdentityResourceId>
        <appSettings>
            <property>
                <name>FUNCTIONS_EXTENSION_VERSION</name>
                <value>~4</value>
            </property>
        </appSettings>
    </configuration>
    ```

1. In the new `configuration` element, make these specific replacements of the ellipses (`...`) values:  

    | Configuration | Value |
    | ---- | ---- |
    |`region` | The region code of your existing function app, such as `eastus`. |
    |`deploymentStorageAccount`| The name of your storage account. |
    |`deploymentStorageContainer`| The name of the deployment share, which comes after the `\` in the `containerUrl` value you obtained. |   
    |`userAssignedIdentityResourceId`| The fully qualified resource ID of your managed identity, which you obtained. | 

1. Save your changes to the _pom.xml_ file. 

You can now use Maven to deploy your code project to your existing app.

## Deploy the function project to Azure

1. From the command prompt, run this command:

    ```console
    mvn clean package azure-functions:deploy
    ```

1. After your deployment succeeds, run this Core Tools command to get the URL endpoint value, including the access key:

    ```
    func azure functionapp list-functions <APP_NAME> --show-keys
    ```
    
    In this example, again replace `<APP_NAME>` with the name of your app.

1. Copy the returned endpoint URL and key, which you use to invoke the function endpoint.

## Deploy the function project to Azure

After you successfully create your function app in Azure, you're ready to deploy your local functions project. Use the [`func azure functionapp publish`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-functionapp-publish>) command to deploy your project to Azure:

```console
func azure functionapp publish <APP_NAME>
```

Replace `<APP_NAME>` with the name of your function app.
