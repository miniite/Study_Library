---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_first_quarkus/04_Deploy_the_app_to_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy serverless Java apps with Quarkus on Azure Functions - Deploy the app to Azure

[← Add dependency injection to the function](<03_Add_dependency_injection_to_the_fu.md>) · [Access and monitor the serverless function on Azure →](<05_Access_and_monitor_the_serverless.md>) · section 4/5 of [Deploy serverless Java apps with Quarkus on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to develop, build, and deploy a serverless Java app by using Quarkus on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. If you haven't already, sign in to your Azure subscription by using the following [az login](https://learn.microsoft.com/en-us/cli/azure/reference-index) command and follow the on-screen directions:

    ```azurecli
    az login
    ```

    > **Note**
    > If multiple Azure tenants are associated with your Azure credentials, you must specify which tenant you want to sign in to. You can do this by using the `--tenant` option. For example: `az login --tenant contoso.onmicrosoft.com`.
    > 
    > Continue the process in the web browser. If no web browser is available or if the web browser fails to open, use device code flow with `az login --use-device-code`.

    After you sign in successfully, the output on your local terminal should look similar to the following:

    ```output
    xxxxxxx-xxxxx-xxxx-xxxxx-xxxxxxxxx 'Microsoft'
    [
        {
            "cloudName": "AzureCloud",
            "homeTenantId": "xxxxxx-xxxx-xxxx-xxxx-xxxxxxx",
            "id": "xxxxxx-xxxx-xxxx-xxxx-xxxxxxxx",
            "isDefault": true,
            "managedByTenants": [],
            "name": "Contoso account services",
            "state": "Enabled",
            "tenantId": "xxxxxxx-xxxx-xxxx-xxxxx-xxxxxxxxxx",
            "user": {
            "name": "user@contoso.com",
            "type": "user"
            }
        }
    ]
    ```

1. Build and deploy the functions to Azure.

    The *pom.xml* file that you generated in the previous step uses `azure-functions-maven-plugin`. Running `mvn install` generates configuration files and a staging directory that `azure-functions-maven-plugin` requires. For `yourResourceGroupName`, use the value that you used previously.

    ```bash
    mvn clean install -DskipTests -DtenantId=<your tenantId from shown previously> -DresourceGroup=<yourResourceGroupName> azure-functions:deploy
    ```

1. During deployment, sign in to Azure. The `azure-functions-maven-plugin` plug-in is configured to prompt for Azure sign-in each time the project is deployed. During the build, output similar to the following appears:

    ```output
    [INFO] Auth type: DEVICE_CODE
    To sign in, use a web browser to open the page https://microsoft.com/devicelogin and enter the code AXCWTLGMP to authenticate.
    ```

    Do as the output says and authenticate to Azure by using the browser and the provided device code. Many other authentication and configuration options are available. The complete reference documentation for `azure-functions-maven-plugin` is available at [Azure Functions: Configuration Details](https://github.com/microsoft/azure-maven-plugins/wiki/Azure-Functions:-Configuration-Details).

1. After authentication, the build should continue and finish. Make sure that output includes `BUILD SUCCESS` near the end.

    ```output
    Successfully deployed the artifact to https://quarkus-demo-123451234.azurewebsites.net
    ```

    You can also find the URL to trigger your function on Azure in the output log:

    ```output
    [INFO] HTTP Trigger Urls:
    [INFO] 	 quarkus : https://quarkus-azure-functions-http-archetype-20220629204040017.azurewebsites.net/api/{*path}
    ```

   It will take a while for the deployment to finish. In the meantime, let's explore Azure Functions in the Azure portal.
