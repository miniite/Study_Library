---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/03_Deploy_your_code_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Deploy your code project

[← Create a Flex Consumption app](<02_Create_a_Flex_Consumption_app.md>) · [Create and deploy your app by using Maven →](<04_Create_and_deploy_your_app_by_usin.md>) · section 3/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For deployment, Flex Consumption plan apps use a Blob storage container to host .zip package files that contain your project code and all libraries that are required for your app to run. For more information, see [Deployment](<../flex_consumption_plan/07_Deployment.md#deployment>).
You can skip this section if you choose to instead [create and deploy your app using Maven](#create-and-deploy-your-app-by-using-maven).

You can choose to deploy your project code to an existing function app using various tools:

Go deployment requires [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/01_Install_the_Azure_Functions_Core_T.md#install-the-azure-functions-core-tools>) version `4.12` or later. Run `func --version` to verify your installed version.

**Azure CLI**

You can use the Azure CLI to upload a deployment package file to the deployment share for a function app in Azure. To make this deployment, you must produce a .zip package file that can run when the package is mounted to your app.
This package file must contain all of the build output files and referenced libraries required for your project to run.
For projects with a large number of libraries, package the root of your project file and request a [remote build].
For Python projects, package the root of your project file and always request a [remote build]. Using a remote build prevents potential issues that can occur when you build a project on Windows to be deployed on Linux.
For Go projects, use Core Tools to create a ready-to-run .zip package locally, then deploy that package with the Azure CLI. Don't request a remote build for Go packages created by `func pack`.
1. Using your preferred development tool, build the code project.

2. Create a .zip file that contains the output of the build directory. For more information, see [Project structure](<../../04_Languages_and_Development/dotnet_isolated_process_guide/03_Project_structure.md#project-structure>).

3. When required, sign in to your Azure account and select the active subscription by using the [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) command.

    ```azurecli
    az login
    ```

4. Run the [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) command to deploy the application package located in the relative `<FILE_PATH>`.

    ```azurecli
    az functionapp deployment source config-zip --src <FILE_PATH> --name <APP_NAME> --resource-group <RESOURCE_GROUP>
    ```
1. Using your preferred development tool, build the code project.

2. Create a .zip file that contains the output of the build directory. For more information, see [Folder structure](<../../04_Languages_and_Development/functions_reference_java/02_Folder_structure.md#folder-structure>).

3. When required, sign in to your Azure account and select the active subscription by using the [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) command.

    ```azurecli
    az login
    ```

4. Run the [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) command to deploy the application package located in the relative `<FILE_PATH>`.

    ```azurecli
    az functionapp deployment source config-zip --src <FILE_PATH> --name <APP_NAME> --resource-group <RESOURCE_GROUP>
    ```
1. Create a .zip file that contains the root directory of your code project. For more information, see [Folder structure](<../../04_Languages_and_Development/functions_reference_powershell/01_Folder_structure.md#folder-structure>).

2. When required, sign in to your Azure account and select the active subscription by using the [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) command.

    ```azurecli
    az login
    ```

3. Run the [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) command to deploy the application package located in the relative `<FILE_PATH>`.

    ```azurecli
    az functionapp deployment source config-zip --src <FILE_PATH> --name <APP_NAME> --resource-group <RESOURCE_GROUP>
    ```
1. Create a .zip file that contains the root directory of your code project. For more information, see [Folder structure](<../../04_Languages_and_Development/functions_reference_node/02_Building_your_function_app.md#folder-structure>).

2. When required, sign in to your Azure account and select the active subscription by using the [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) command.

    ```azurecli
    az login
    ```

3. Run the [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) command to deploy the application package located in the relative `<FILE_PATH>`.

    ```azurecli
    az functionapp deployment source config-zip --src <FILE_PATH> --name <APP_NAME> --resource-group <RESOURCE_GROUP> --build-remote true
    ```

    Make sure to set `--build-remote true` to perform a [remote build].
1. Create a .zip file that contains the root directory of your code project. For more information, see [Folder structure](<../../04_Languages_and_Development/functions_reference_python/_index.md>).

2. When required, sign in to your Azure account and select the active subscription by using the [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) command.

    ```azurecli
    az login
    ```

3. Run the [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) command to deploy the application package located in the relative `<FILE_PATH>`.

    ```azurecli
    az functionapp deployment source config-zip --src <FILE_PATH> --name <APP_NAME> --resource-group <RESOURCE_GROUP> --build-remote true
    ```

    Make sure to set `--build-remote true` to perform a [remote build].
1. In your root project folder, run this Core Tools command to build and package your Go project:

    ```console
    func pack
    ```

    By default, the output .zip file has the same name as your project folder.

2. When required, sign in to your Azure account and select the active subscription using the [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) command.

    ```azurecli
    az login
    ```

3. Run the [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) command to deploy the package located in `<ZIP_FILE_PATH>`.

    ```azurecli
    az functionapp deployment source config-zip --resource-group <RESOURCE_GROUP> --name <APP_NAME> --src <ZIP_FILE_PATH>
    ```

**Continuous Deployment**

Azure Functions provides both a custom GitHub Action and a custom Azure Pipelines Task to support continuous deployment. To learn how to incorporate these tools into your CI/CD pipelines, see the following guides:

- [Build and deploy using Azure Pipelines](<../../08_Deployment_and_Integration/functions_how_to_azure_devops.md>)
- [Build and deploy using GitHub Actions](<../../08_Deployment_and_Integration/functions_how_to_github_actions/_index.md>)

**Core Tools**

1. In your root project folder, run this [`func azure functionapp publish`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-core-tools-reference#func-azure-functionapp-publish) command:

    ```console
    func azure functionapp publish <APP_NAME>
    ```
    In this example, replace `<APP_NAME>` with the name of your app. A successful deployment shows results similar to the following output (truncated for simplicity):

    <pre>
    ...
    
    Getting site publishing info...
    Creating archive for current directory...
    Performing remote build for functions project.
    
    ...
    
    Deployment successful.
    Remote build succeeded!
    Syncing triggers...
    Functions in msdocs-azurefunctions-qs:
        HttpExample - [httpTrigger]
            Invoke url: https://msdocs-azurefunctions-qs.azurewebsites.net/api/httpexample
    </pre>

1. In your local terminal or command prompt, run this command to get the URL endpoint value, including the access key:

    ```
    func azure functionapp list-functions <APP_NAME> --show-keys
    ```
    
    In this example, again replace `<APP_NAME>` with the name of your app.

1. Copy the returned endpoint URL and key, which you use to invoke the function endpoint.

**Visual Studio Code**

> **Important**
> Deploying to an existing function app always overwrites the contents of that app in Azure.

1. In the command palette, enter and then select **Azure Functions: Deploy to Function App**.  

1. Select the function app you just created. When prompted about overwriting previous deployments, select **Deploy** to deploy your function code to the new function app resource.

1. When deployment is completed, select **View Output** to view the creation and deployment results, including the Azure resources that you created. If you miss the notification, select the bell icon in the lower-right corner to see it again.

    ![Screenshot of the View Output window.](<../../_media/function_create_notifications_01417a.png>)

---
