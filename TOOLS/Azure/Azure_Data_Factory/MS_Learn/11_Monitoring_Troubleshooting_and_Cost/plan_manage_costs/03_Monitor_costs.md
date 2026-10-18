---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/plan_manage_costs/03_Monitor_costs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/plan-manage-costs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Plan to manage costs for Azure Data Factory - Monitor costs

[← Understand the full billing model for Azure Data Factory](<02_Understand_the_full_billing_model.md>) · [Create budgets →](<04_Create_budgets.md>) · section 3/5 of [Plan to manage costs for Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to plan for and manage costs for Azure Data Factory by using cost analysis in the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/plan-manage-costs](https://learn.microsoft.com/en-us/azure/data-factory/plan-manage-costs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Data Factory costs can be monitored at the factory, pipeline, pipeline-run and activity-run levels.

### Monitor costs at factory level with Cost Analysis

As you use Azure resources with Data Factory, you incur costs. Azure resource usage unit costs vary by time intervals (seconds, minutes, hours, and days) or by unit usage (bytes, megabytes, and so on.) As soon as Data Factory use starts, costs are incurred and you can see the costs in [cost analysis](https://learn.microsoft.com/en-us/azure/data-factory/../cost-management-billing/costs/quick-acm-cost-analysis).

When you use cost analysis, you view Data Factory costs in graphs and tables for different time intervals. Some examples are by day, current and prior month, and year. You also view costs against budgets and forecasted costs. Switching to longer views over time can help you identify spending trends. And you see where overspending might have occurred. If you've created budgets, you can also easily see where they're exceeded.

To view Data Factory costs in cost analysis:

1. Sign in to the Azure portal.
2. Open the scope in the Azure portal and select **Cost analysis** in the menu. For example, go to **Subscriptions**, select a subscription from the list, and then select  **Cost analysis** in the menu. Select **Scope** to switch to a different scope in cost analysis.
3. By default, cost for services are shown in the first donut chart. Select the area in the chart labeled Azure Data Factory v2.

Actual monthly costs are shown when you initially open cost analysis. Here's an example showing all monthly usage costs.

![Example showing accumulated costs for a subscription](<../../_media/all_costs_87ff03.png>)

- To narrow costs for a single service, like Data Factory, select **Add filter** and then select **Service name**. Then, select **Azure Data Factory v2**.

Here's an example showing costs for just Data Factory.

![Example showing accumulated costs for ServiceName](<../../_media/service_specific_cost_a47e09.png>)

In the preceding example, you see the current cost for the service. Costs by Azure regions (locations) and Data Factory costs by resource group are also shown. From here, you can explore costs on your own.

### Monitor costs at pipeline level with Cost Analysis

In certain cases, you may want a granular breakdown of cost of operations within our factory, for instance, for charge back purposes. Integrating Azure Billing [cost analysis](https://learn.microsoft.com/en-us/azure/data-factory/../cost-management-billing/costs/quick-acm-cost-analysis) platform, Data Factory can separate out billing charges for each pipeline. By **opting in** Azure Data Factory detailed billing reporting for a factory, you can better understand how much each pipeline is costing you, within the aforementioned factory.

You need to opt in for _each_ factory that you want detailed billing for. To turn on per pipeline detailed billing feature,

1. Go to Azure Data Factory portal
1. Under _Manage_ tab, select _Factory setting_ in _General_ section
1. Select _Showing billing report_ by pipeline
1. Publish the change

![Screenshot of steps to enable per pipeline billing feature.](<../../_media/per_pipeline_enable_308264.png>)

> **Note**
> The detailed pipeline billing settings is _not_ included in the exported ARM templates from your factory. That means [Continuous Integration and Delivery (CI/CD)](<../../13_Authoring_Deployment_and_Scenarios/continuous_integration_delivery_improvements/_index.md>) will not overwrite billing behaviors for the factory. This allows you to set different billing behaviors for development, test, and production factories.

Once the feature is enabled, each pipeline will have a separate entry in our Billing report: It shows _exactly_ how much each pipeline costs, in the selected time interval. It allows you to identify spending trends, and notice overspending, if any occurred.

![Screenshot of example showing granular cost for a pipeline.](<../../_media/per_pipeline_billing_statement_39089a.png>)

Using the graphing tools of Cost Analysis, you get similar charts and trends lines as shown [above](#monitor-costs-at-factory-level-with-cost-analysis), but for individual pipelines. You also get the summary view by factory name, as factory name is included in billing report, allowing for proper filtering when necessary.

The change _only_ impacts how bills are emitted going forward, and does not change past charges. Please give some time before the change populate to billing report: typically, the change is reflected within 1 day.

> **Warning**
> By opting in the per billing setting, there will be one entry for each pipeline in your factory. Please be particularly aware if you have excessive amount of pipelines in the factory, as it may significantly lengthen and complicate your billing report.

#### Limitations

Following are known limitations of per pipeline billing features. These billing meters won't file under the pipeline that spins it, but instead will file under a fall-back line item for your factory.

- Data Factory Operations charges, including Read/Write and Monitoring
- Charges for [Azure Data Factory SQL Server Integration Services (SSIS) nodes](<../../03_Tutorials/tutorial_deploy_ssis_packages_azure/_index.md>)
- If you have [Time to Live (TTL)](<../../07_Mapping_Data_Flows_and_Transforms/concepts_integration_runtime_performance.md#time-to-live>) configured for Azure Integration Runtime (Azure IR), Data Flow activities run on these IR won't file under individual pipelines.

### Monitor consumption at pipeline-run level in Azure Data Factory

Depending on the types of activities you have in your pipeline, how much data you're moving and transforming, and the complexity of the transformation, executing a pipeline will spin different billing meters in Azure Data Factory.

You can view the amount of consumption for different meters for individual pipeline runs in the Azure Data Factory user experience. To open the monitoring experience, select the **Monitor & Manage** tile in the data factory blade of the [Azure portal](https://portal.azure.com/). If you're already in the ADF UX, select on the **Monitor** icon on the left sidebar. The default monitoring view is list of pipeline runs.

Clicking the **Consumption** button next to the pipeline name will display a pop-up window showing you the consumption for your pipeline run aggregated across all of the activities within the pipeline.

![Pipeline run consumption](<../../_media/pipeline_run_consumption_0defd9.png>)

![Pipeline consumption details](<../../_media/pipeline_consumption_details_b3df00.png>)

The pipeline run consumption view shows you the amount consumed for each ADF meter for the specific pipeline run, but it doesn't show the actual price charged, because the amount billed to you is dependent on the type of Azure account you have and the type of currency used.  To view the full list of supported account types, see [Understand Cost Management data](https://learn.microsoft.com/en-us/azure/data-factory/../cost-management-billing/costs/understand-cost-mgt-data).

### Monitor consumption at activity-run level in Azure Data Factory

Once you understand the aggregated consumption at pipeline-run level, there are scenarios where you need to further drill down and identify which is the most costly activity within the pipeline.

To see the consumption at activity-run level, go to your data factory **Author & Monitor** UI. From the **Monitor** tab where you see a list of pipeline runs, select the **pipeline name** link to access the list of activity runs in the pipeline run.  Select on the **Output** button next to the activity name and look for **billableDuration** property in the JSON output:

Here's a sample out from a copy activity run:

![Copy output](<../../_media/copy_output_5ccd2c.png>)

And here's a sample out from a Mapping Data Flow activity run:

![Dataflow output](<../../_media/dataflow_output_cb42e2.png>)
