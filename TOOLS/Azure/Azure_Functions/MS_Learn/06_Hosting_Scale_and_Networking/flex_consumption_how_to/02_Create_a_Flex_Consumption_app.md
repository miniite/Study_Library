---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/02_Create_a_Flex_Consumption_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Create a Flex Consumption app

[← Prerequisites](<01_Prerequisites.md>) · [Deploy your code project →](<03_Deploy_your_code_project.md>) · section 2/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section shows you how to create a function app in the Flex Consumption plan by using either the Azure CLI, Azure portal, or Visual Studio Code. For an example of creating an app in a Flex Consumption plan using Bicep/ARM templates, see the [Flex Consumption repository](https://github.com/Azure-Samples/azure-functions-flex-consumption-samples/blob/main/README.md#iac-samples-overview).
You can skip this section if you choose to instead [create and deploy your app using Maven](#create-and-deploy-your-app-by-using-maven).

To support your function code, you need to create three resources:

- A [resource group](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/overview), which is a logical container for related resources.
- A [Storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-account-create), which is used to maintain state and other information about your functions.
- A function app in the Flex Consumption plan, which provides the environment for executing your function code. A function app maps to your local function project and lets you group functions as a logical unit for easier management, deployment, and sharing of resources in the Flex Consumption plan.

**Azure CLI**

1. If you haven't done so already, sign in to Azure:

    ```azurecli
    az login
    ```

    The [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) command signs you into your Azure account.

2. Use the `az functionapp list-flexconsumption-locations` command to review the list of regions that currently support Flex Consumption in alphabetical order. 

    ```azurecli-interactive
    az functionapp list-flexconsumption-locations --query "sort_by(@, &name)[].{Region:name}" -o table
    ```

3. Create a resource group in one of the currently supported regions listed by the command in the previous step.

    ```azurecli
    az group create --name <RESOURCE_GROUP> --location <REGION>
    ```

    In the previous command, replace `<RESOURCE_GROUP>` with a value that's unique in your subscription and `<REGION>` with one of the currently supported regions. The [az group create](https://learn.microsoft.com/en-us/cli/azure/group#az-group-create) command creates a resource group.

4. Create a general-purpose storage account in your resource group and region:

    ```azurecli
    az storage account create --name <STORAGE_NAME> --location <REGION> --resource-group <RESOURCE_GROUP> --sku Standard_LRS --allow-blob-public-access false
    ```

    In the previous example, replace `<STORAGE_NAME>` with a name that's appropriate to you and unique in Azure Storage. Names must contain three to 24 characters consisting of numbers and lowercase letters only. `Standard_LRS` specifies a general-purpose account that Azure Functions supports according to [storage account requirements](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/02_Storage_account_requirements.md#storage-account-requirements>). The [az storage account create](https://learn.microsoft.com/en-us/cli/azure/storage/account#az-storage-account-create) command creates the storage account.

    > **Important**
> The storage account is used to store important app data, sometimes including the application code itself. You should limit access from other apps and users to the storage account.

5. Create the function app in Azure:
    ::: zone pivot="programming-language-csharp"
    ```azurecli
    az functionapp create --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_NAME> --flexconsumption-location <REGION> --runtime dotnet-isolated --runtime-version 8.0
    ```

    [C# apps that run in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) aren't currently supported when running in a Flex Consumption plan.
    ::: zone-end
    ::: zone pivot="programming-language-java"
    ```azurecli
    az functionapp create --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_NAME> --flexconsumption-location <REGION> --runtime java --runtime-version 17
    ```

    ::: zone-end
    ::: zone pivot="programming-language-javascript,programming-language-typescript"
    ```azurecli
    az functionapp create --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_NAME> --flexconsumption-location <REGION> --runtime node --runtime-version 22
    ```
    ::: zone-end
    ::: zone pivot="programming-language-python"
    ```azurecli
    az functionapp create --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_NAME> --flexconsumption-location <REGION> --runtime python --runtime-version 3.11
    ```

    For Python apps, Python 3.10 is also currently supported.
    ::: zone-end
    ::: zone pivot="programming-language-powershell"
    ```azurecli
    az functionapp create --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_NAME> --flexconsumption-location <REGION> --runtime powershell --runtime-version 7.6
    ```
    ::: zone-end
    ::: zone pivot="programming-language-go"
    ```azurecli
    az functionapp create --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_NAME> --flexconsumption-location <REGION> --runtime go --runtime-version 1.0 --functions-version 4
    az resource update --resource-group <RESOURCE_GROUP> --resource-type Microsoft.Web/sites --name <APP_NAME> --set properties.siteConfig.http20Enabled=false
    ```

    The `az resource update` command disables HTTP/2 on the function app, which is required during the Go public preview.
    ::: zone-end
    In this example, replace both `<RESOURCE_GROUP>` and `<STORAGE_NAME>` with the resource group and the name of the account you used in the previous step, respectively. Also replace `<APP_NAME>` with a globally unique name appropriate to you. The `<APP_NAME>` is also the default domain name server (DNS) domain for the function app. The [`az functionapp create`] command creates the function app in Azure.

    The `az functionapp create` command creates a function app running in the Flex Consumption plan.

    Because you created the app without specifying [always ready instances](#set-always-ready-instance-counts), your app only incurs costs when actively executing functions. The command also creates an associated Azure Application Insights instance in the same resource group, with which you can monitor your function app and view logs. For more information, see [Monitor Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/_index.md>).

**Azure portal**

1. In the [Azure portal](https://portal.azure.com), from the menu or the **Home** page, select **Create a resource**.

1. Select **Get started** and then **Create** under **Function App**.

1. Under **Select a hosting option**, choose **Flex Consumption** > **Select**.   

1. On the **Basics** page, use the function app settings as specified in the following table:

    | Setting      | Suggested value  | Description |
    | ------------ | ---------------- | ----------- |
    | **Subscription** | Your subscription | The subscription in which you create your new function app. |
    | **[Resource Group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-resource-manager/management/overview)** |  *myResourceGroup* | Name for the new resource group in which you create your function app. |
    | **Function App name** | Globally unique name | Name that identifies your new function app. Valid characters are `a-z` (case insensitive), `0-9`, and `-`.  |
    |**Region**| Preferred region | Select a [region](https://azure.microsoft.com/regions/) that's near you or near other services that your functions can access. Unsupported regions aren't displayed. For more information, see [View currently supported regions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-how-to#view-currently-supported-regions).|
    | **Runtime stack** | Preferred language | Choose one of the supported language runtime stacks. In-portal editing using Visual Studio Code for the Web is currently only available for Node.js, PowerShell, and Python apps. C# class library and Java functions must be [developed locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local#local-development-environments).  |
    |**Version**| Language version | Choose a supported version of your language runtime stack. |
    |**Instance size** | Default | Determines the amount of instance memory allocated for each instance of your app. For more information, see [Instance sizes](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan#instance-sizes).|

1. On the **Storage** page, accept the default behavior of creating a new [default host storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/storage-considerations) or choose to use an existing storage account.

6. On the **Monitoring** page, make sure that **Enable Application Insights** is selected. Accept the default to create a new Application Insights instance, or else choose to use an existing instance. When you create an Application Insights instance, you're also asked to select a Log Analytics **Workspace**.

7. On the **Authentication** page, change the **Authentication type** to **Managed identity** for all resources. With this option, a user-assigned managed identity is also created that your app uses to access these Azure resources using Microsoft Entra ID authentication. Managed identities with Microsoft Entra ID provides the highest level of security for connecting to Azure resources.   

8. Accept the default options in the remaining tabs and then select **Review + create** to review the app configuration you chose.

9. When you're satisfied, select **Create** to provision and deploy the function app and related resources.

10. Select the **Notifications** icon in the upper-right corner of the portal and watch for the **Deployment succeeded** message.

11. Select **Go to resource** to view your new function app. You can also select **Pin to dashboard**. Pinning makes it easier to return to this function app resource from your dashboard.

    ![Screenshot of deployment notification.](<../../_media/function_app_create_notification_new_31ca6a.png>)

**Visual Studio Code**

1.  Press F1, and in the command pallet enter **Azure Functions: Create function app in Azure...(Advanced)**.

1. If you're not signed in, you're prompted to **Sign in to Azure**. You can also **Create a free Azure account**. After signing in from the browser, go back to Visual Studio Code.

1. Following the prompts, provide this information:

    | Prompt |  Selection |
    | ------ |  ----------- |
    | Enter a globally unique name for the new function app. | Type a globally unique name that identifies your new function app and then select Enter. Valid characters for a function app name are `a-z`, `0-9`, and `-`. |
    | Select a hosting plan. | Choose **Flex Consumption**. |
    | Select a runtime stack. | Choose one of the supported language stack versions. |
    | Select a resource group for new resources. | Choose **Create new resource group** and type a resource group name, like `myResourceGroup`, and then select enter. You can also select an existing resource group. |
    | Select a location for new resources. | Select a location in a supported [region](https://azure.microsoft.com/regions/) near you or near other services that your functions access. Unsupported regions aren't displayed. |
    | Select a storage account. | Choose **Create new storage account** and at the prompt provide a globally unique name for the new storage account used by your function app and then select Enter. Storage account names must be between 3 and 24 characters long and can contain only numbers and lowercase letters. You can also select an existing account. |
    | Select an Application Insights resource for your app. | Choose **Create new Application Insights resource** and at the prompt provide the name for the instance used to store runtime data from your functions.|

    A notification appears after your function app is created. Select **View Output** in this notification to view the creation and deployment results, including the Azure resources that you created.

---
