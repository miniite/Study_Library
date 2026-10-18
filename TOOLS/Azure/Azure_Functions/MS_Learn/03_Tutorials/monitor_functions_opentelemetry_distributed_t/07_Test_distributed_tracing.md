---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/monitor_functions_opentelemetry_distributed_t/07_Test_distributed_tracing"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Monitor Azure Functions with OpenTelemetry distributed tracing - Test distributed tracing

[← Deploy to Azure](<06_Deploy_to_Azure.md>) · [overview ↑](<_index.md>) · section 7/7 of [Tutorial: Monitor Azure Functions with OpenTelemetry distributed tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to implement OpenTelemetry distributed tracing across multiple function calls in your function app. See how to monitor function calls, track performance, and gain observability into your serverless applications using Application Insights integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing](https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-opentelemetry-distributed-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now you can test the OpenTelemetry distributed tracing functionality by calling your deployed functions and observing the telemetry in Application Insights.

### Invoke the function on Azure

You can invoke your function endpoints in Azure by making HTTP requests to their URLs. Since the HTTP functions in this template are configured with anonymous access, you don't need any function keys.

1. In your local terminal or command prompt, run this command to get the function app name and construct the URL:

    ```bash
    APP_NAME=$(azd env get-value AZURE_FUNCTION_NAME)
    echo "Function URL: https://$APP_NAME.azurewebsites.net/api/first_http_function"
    ```

    The `azd env get-value` command gets your function app name from the local environment.

1. Test the function in your browser by going to the URL:

    ```
    https://your-function-app.azurewebsites.net/api/first_http_function
    ```

    Replace `your-function-app` with your actual function app name from the previous step. This single request creates a distributed trace that flows through all three functions.

### View distributed tracing in Application Insights

After invoking the function, you can observe the complete distributed trace in Application Insights:

>**Note**
>It might take a few minutes for telemetry data to appear in Application Insights after invoking your function. If you don't see data immediately, wait a few minutes and refresh the view.

1. Go to your Application Insights resource in the Azure portal (you can find it in the same resource group as your function app).

1. Open the **Application map** to see the distributed trace across all three functions. You should see the flow from the HTTP request through your functions and to Service Bus.

1. Check the **Transaction search** to find your request and see the complete trace timeline. Search for transactions from your function app.

1. Select a specific transaction to see the end-to-end trace that shows:
   - The HTTP request to `first_http_function`
   - The internal HTTP call to `second_http_function`
   - The Service Bus message being sent
   - The `servicebus_queue_trigger` processing the message from Service Bus

1. In the trace details, you can see:
   - **Timing information**: How long each step took
   - **Dependencies**: The connections between functions
   - **Logs**: Application logs correlated with the trace
   - **Performance metrics**: Response times and throughput

This example demonstrates end-to-end distributed tracing across multiple Azure Functions with OpenTelemetry integration, providing complete visibility into your application's behavior and performance.

## Redeploy your code

Run the `azd up` command as many times as you need to both provision your Azure resources and deploy code updates to your function app. 

>**Note**
>The latest deployment package always overwrites deployed code files.

Your initial responses to `azd` prompts and any environment variables that `azd` generates are stored locally in your named environment. Use the `azd env get-values` command to review all of the variables in your environment that the command uses when creating Azure resources.

## Clean up resources

When you're done working with your function app and related resources, use this command to delete the function app and its related resources from Azure and avoid incurring any further costs:

```console
azd down --no-prompt
```

>**Note**
>The `--no-prompt` option instructs `azd` to delete your resource group without a confirmation from you. 
>
>This command doesn't affect your local code project.

## Related content

+ [Use OpenTelemetry with Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/opentelemetry_howto/_index.md>)
+ [Monitor Azure Functions with Application Insights](<../../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/_index.md>)
