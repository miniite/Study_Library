---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/iterative_development_debugging"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/iterative-development-debugging"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Iterative development and debugging with Azure Data Factory and Synapse Analytics pipelines

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/iterative-development-debugging)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to develop and debug Data Factory and Synapse Analytics pipelines iteratively with the service UI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/iterative-development-debugging](https://learn.microsoft.com/en-us/azure/data-factory/iterative-development-debugging); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Azure Data Factory and Synapse Analytics supports iterative development and debugging of pipelines. These features allow you to test your changes before creating a pull request or publishing them to the service. 

For an eight-minute introduction and demonstration of this feature, watch the following video:

> [!VIDEO https://learn.microsoft.com/Shows/Azure-Friday/Iterative-development-and-debugging-with-Azure-Data-Factory/player]

## Debugging a pipeline

As you author using the pipeline canvas, you can test your activities using the **Debug** capability. When you do test runs, you don't have to publish your changes to the service before you select **Debug**. This feature is helpful in scenarios where you want to make sure that the changes work as expected before you update the workflow.

![Debug capability on the pipeline canvas](<../_media/iterative_development_1_b4472c.png>)

As the pipeline is running, you can see the results of each activity in the **Output** tab of the pipeline canvas.

View the results of your test runs in the **Output** window of the pipeline canvas.

![Output window of the pipeline canvas](<../_media/iterative_development_2_1a1407.png>)

After a test run succeeds, add more activities to your pipeline and continue debugging in an iterative manner. You can also **Cancel** a test run while it is in progress.

> **Important**
> Selecting **Debug** actually runs the pipeline. For example, if the pipeline contains copy activity, the test run copies data from source to destination. As a result, we recommend that you use test folders in your copy activities and other activities when debugging. After you've debugged the pipeline, switch to the actual folders that you want to use in normal operations.

### Setting breakpoints

The service allows for you to debug a pipeline until you reach a particular activity on the pipeline canvas. Put a breakpoint on the activity until which you want to test, and select **Debug**. The service ensures that the test runs only until the breakpoint activity on the pipeline canvas. This *Debug Until* feature is useful when you don't want to test the entire pipeline, but only a subset of activities inside the pipeline.

![Breakpoints on the pipeline canvas](<../_media/iterative_development_3_90cae3.png>)

To set a breakpoint, select an element on the pipeline canvas. A *Debug Until* option appears as an empty red circle at the upper right corner of the element.

![Before setting a breakpoint on the selected element](<../_media/iterative_development_4_eac14b.png>)

After you select the *Debug Until* option, it changes to a filled red circle to indicate the breakpoint is enabled.

![After setting a breakpoint on the selected element](<../_media/iterative_development_5_627fd2.png>)

## Monitoring debug runs

When you run a pipeline debug run, the results will appear in the **Output** window of the pipeline canvas. The output tab will only contain the most recent run that occurred during the current browser session. 

![Output window of the pipeline canvas](<../_media/iterative_development_2_1a1407.png>)

To view a historical view of debug runs or see a list of all active debug runs, you can go into the **Monitor** experience. 

**Azure Data Factory**
![Select the View active debug runs icon](<../_media/view_debug_runs_398e97.png>)

**Synapse Analytics**
![Select the View active debug runs icon](<../_media/view_debug_runs_synapse_d39d8e.png>)

---

> **Note**
> The service only persists debug run history for 15 days. 

## Debugging mapping data flows

Mapping data flows allow you to build code-free data transformation logic that runs at scale. When building your logic, you can turn on a debug session to interactively work with your data using a live Spark cluster. To learn more, read about [mapping data flow debug mode](<../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_debug_mode/_index.md>).

You can monitor active data flow debug sessions in the **Monitor** experience.

![View data flow debug sessions](<../_media/view_dataflow_debug_sessions_5ba733.png>)

Data preview in the data flow designer and pipeline debugging of data flows are intended to work best with small samples of data. However, if you need to test your logic in a pipeline or data flow against large amounts of data, increase the size of the Azure Integration Runtime being used in the debug session with more cores and a minimum of general purpose compute.
 
### Debugging a pipeline with a data flow activity

When executing a debug pipeline run with a data flow, you have two options on which compute to use. You can either use an existing debug cluster or spin up a new just-in-time cluster for your data flows.

Using an existing debug session will greatly reduce the data flow start up time as the cluster is already running, but is not recommended for complex or parallel workloads as it may fail when multiple jobs are run at once.

Using the activity runtime will create a new cluster using the settings specified in each data flow activity's integration runtime. This allows each job to be isolated and should be used for complex workloads or performance testing. You can also control the TTL in the Azure IR so that the cluster resources used for debugging will still be available for that time period to serve additional job requests.

> **Note**
> If you have a pipeline with data flows executing in parallel or data flows that need to be tested with large datasets, choose "Use Activity Runtime" so that the service can use the Integration Runtime that you've selected in your data flow activity. This will allow the data flows to execute on multiple clusters and can accommodate your parallel data flow executions.

![Running a pipeline with a dataflow](<../_media/iterative_development_dataflow_7ba2c4.png>)

## Related content

After testing your changes, promote them to higher environments using [continuous integration and deployment](<continuous_integration_delivery/_index.md>).
