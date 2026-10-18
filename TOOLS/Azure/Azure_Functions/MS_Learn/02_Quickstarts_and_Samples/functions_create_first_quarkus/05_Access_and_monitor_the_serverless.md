---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_first_quarkus/05_Access_and_monitor_the_serverless"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy serverless Java apps with Quarkus on Azure Functions - Access and monitor the serverless function on Azure

[← Deploy the app to Azure](<04_Deploy_the_app_to_Azure.md>) · [overview ↑](<_index.md>) · section 5/5 of [Deploy serverless Java apps with Quarkus on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to develop, build, and deploy a serverless Java app by using Quarkus on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-quarkus); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Sign in to [the portal](https://aka.ms/publicportal) and ensure that you've selected the same tenant and subscription that you used in the Azure CLI.

1. Type **function app** on the search bar at the top of the Azure portal and select the Enter key. Your function app should be deployed and show up with the name `<yourResourceGroupName>-function-quarkus`.

    ![Screenshot that shows the function app in the portal.](<../../_media/azure_function_app_0089c2.png>)

1. Select the function app to show detailed information, such as **Location**, **Subscription**, **URL**, **Metrics**, and **App Service Plan**. Then, select the **URL** value.

    ![Screenshot that shows a URL and other function app details.](<../../_media/azure_function_app_detail_4a5608.png>)

1. Confirm that the welcome page says your function app is "up and running."

    ![Screenshot that shows the welcome page for a function app.](<../../_media/azure_function_app_ready_2eaf50.png>)

1. Invoke the `greeting` function by using the following `curl` command on your local terminal.

    > **Important**
    > Replace `YOUR_HTTP_TRIGGER_URL` with your own function URL that you find in the Azure portal or output.

    ```bash
    curl -d '"Dan on Azure"' -X POST https://YOUR_HTTP_TRIGGER_URL/api/greeting
    ```

    The output should look similar to the following:

    ```output
    "Welcome to build Serverless Java with Quarkus on Azure Functions, Dan on Azure"
    ```

    You can also access the other function (`funqyHello`) by using the following `curl` command:

    ```bash
    curl https://YOUR_HTTP_TRIGGER_URL/api/funqyHello
    ```

    The output should be the same as what you observed earlier:

    ```output
    "hello funqy"
    ```

    If you want to exercise the basic metrics capability in the Azure portal, try invoking the function within a shell `for` loop:

    ```bash
    for i in {1..100}; do curl -d '"Dan on Azure"' -X POST https://YOUR_HTTP_TRIGGER_URL/api/greeting; done
    ```

    After a while, you'll see some metrics data in the portal.

    ![Screenshot that shows function metrics in the portal.](<../../_media/portal_metrics_4c520b.png>)

Now that you've opened your Azure function in the portal, here are more features that you can access from the portal:

* Monitor the performance of your Azure function. For more information, see [Monitoring Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/monitor_functions.md>).
* Explore telemetry. For more information, see [Analyze Azure Functions telemetry in Application Insights](<../../07_Security_Monitoring_and_Troubleshooting/analyze_telemetry_data/_index.md>).
* Set up logging. For more information, see [Enable streaming execution logs in Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/streaming_logs.md>).

## Clean up resources

If you don't need these resources, you can delete them by running the following command:

```azurecli
az group delete --name <yourResourceGroupName> --yes
```

## Next steps

In this article, you learned how to:
> [!div class="checklist"]
>
> * Run Quarkus dev mode.
> * Deploy a Funqy app to Azure functions by using `azure-functions-maven-plugin`.
> * Examine the performance of the function in the portal.

To learn more about Azure Functions and Quarkus, see the following articles and references:

* [Azure Functions Java developer guide](<../../04_Languages_and_Development/functions_reference_java/_index.md>)
* [Quickstart: Create a Java function in Azure using Visual Studio Code](<../how_to_create_function_vs_code/_index.md>)
* [Azure Functions documentation](https://learn.microsoft.com/en-us/azure/azure-functions/index.yml)
* [Quarkus guide to deploying on Azure](https://quarkus.io/guides/deploying-to-azure-cloud)
