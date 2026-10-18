---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/streaming_logs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/streaming-logs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable streaming execution logs in Azure Functions

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/streaming-logs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how you can stream logs for functions in near real time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/streaming-logs](https://learn.microsoft.com/en-us/azure/azure-functions/streaming-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

While developing an application, you often want to see what's being written to the logs in near real time when running in Azure.

There are two ways to view the stream of log files that your function executions generate.

**Live Metrics**

When your function app is [connected to Application Insights](<configure_monitoring/07_Enable_Application_Insights_integr.md#enable-application-insights-integration>), you can use [Live Metrics Stream](https://learn.microsoft.com/en-us/azure/azure-monitor/app/live-stream) to view log data and other metrics in near real-time in the Azure portal. Live Metrics stream is *the recommended way to view streaming logs* it supports all plan types and is the method to use when monitoring functions running on multiple-instances. It also uses [sampled data](<configure_monitoring/04_Configure_sampling.md#configure-sampling>), so it can protect you from producing too much data during times of peak loads. 

>**Important**
>By default, the Live Metrics stream includes logs from all apps connected to a given Application Insights instance. When you have more than one app sending log data, you should [filter your log stream data](https://learn.microsoft.com/en-us/azure/azure-monitor/app/live-stream#filter-by-server-instance).  

**Built-in logs**

The App Service platform lets you view a stream of your application log files. This method is equivalent to the output seen when you debug your functions during [local development](<../04_Languages_and_Development/functions_develop_local/_index.md>) and when you use the **Test** tab in the portal. All log-based information is displayed. For more information, see [Stream logs](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/troubleshoot-diagnostic-logs#stream-logs). This streaming method supports only a single instance, and can't be used with an app running on Linux in a Consumption plan. When your function is scaled to multiple instances, data from other instances isn't shown using this method. 

---

Log streams can be viewed both in the portal and in most local development environments. The way that you enable and view streaming logs depends on your log streaming method, either Live Metrics or built-in. 

**Azure portal**

1. To view the Live Metrics Stream for your app, select the **Overview** tab of your function app.

1. When you have Application Insights enabled, you see an **Application Insights** link under **Configured features**. This link takes you to the Application Insights page for your app.

1. In Application Insights, select **Live Metrics Stream**. [Sampled log entries](<configure_monitoring/04_Configure_sampling.md#configure-sampling>) are displayed under **Sample Telemetry**.

![Screenshot showing how to view Live Metrics Stream in the portal.](<../_media/live_metrics_stream_3395af.png>)

**Visual Studio Code**

Run this command in the Terminal to display the Live Metrics Stream in a new browser window:

```bash
func azure functionapp logstream <FunctionAppName> --browser
```

**Core Tools**

Use this command to display the Live Metrics Stream in a new browser window:

```bash
func azure functionapp logstream <FunctionAppName> --browser
```

**Azure portal**

To view streaming logs in the portal, select the **Platform features** tab in your function app. Then, under **Monitoring**, choose **Log streaming**.

![Screenshot showing how to enable streaming logs in the portal.](<../_media/enable_streaming_logs_portal_5e1c5c.png>)

This setting connects your app to the log streaming service and application logs are displayed in the window. You can toggle between **Application logs** and **Web server logs**.  

![Screenshot showing how to view streaming logs in the portal.](<../_media/streaming_logs_window_b0628c.png>)

>**Important**
>By default, the Application Logs stream includes logs from all apps connected to a given Application Insights instance. When you have more than one app sending data, you might need to switch to a filtered view per app in Live Metrics or use the per Functions logs. 

**Visual Studio Code**

To turn on the streaming logs for your function app in Azure:

1. Select F1 to open the command palette, and then search for and run the command **Azure Functions: Start Streaming Logs**.

1. Select your function app in Azure, and then select **Yes** to enable application logging for the function app.

1. Trigger your functions in Azure. Notice that log data is displayed in the Output window in Visual Studio Code.

1. When you're done, remember to run the command **Azure Functions: Stop Streaming Logs** to disable logging for the function app.

**Core Tools**

Use the [`func azure functionapp logstream`](<../11_Reference/functions_core_tools_reference/11_func_azure_functionapp.md#func-azure-functionapp-list-functions>) command to start receiving streaming logs of a specific function app running in Azure, as in this example:

```bash
func azure functionapp logstream <FunctionAppName>
```

---

## Next steps

- [Monitor Azure Functions](<functions_monitoring/_index.md>)
- [Analyze Azure Functions telemetry in Application Insights](<analyze_telemetry_data/_index.md>)
