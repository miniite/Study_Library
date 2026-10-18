---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/apply_finops/03_Example_scenarios"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-finops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying FinOps to Azure Data Factory - Example scenarios

[← Understanding Azure Data Factory pricing](<02_Understanding_Azure_Data_Factory_p.md>) · [Budgeting →](<04_Budgeting.md>) · section 3/6 of [Applying FinOps to Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to apply FinOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-finops](https://learn.microsoft.com/en-us/azure/data-factory/apply-finops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Let's look at several examples of common data factory scenarios and estimated costs associated with each workload.  As we work through each example, keep these standards for data factory costs in mind:

- When you review your bill, keep in mind that data factory rounds up to the minute for each activity duration (that is, 1 min 1 sec = 2-min billing).
- The following examples are based on common scenarios and show estimated costs.
- Other costs can be incurred from the data stores and external services in Azure that you utilize.
- Your actual costs can differ slightly from these examples based on the sales contract terms that you have with Microsoft.
- This link provides more examples: [Understanding Azure Data Factory pricing through examples](https://learn.microsoft.com/en-us/azure/data-factory/pricing-concepts).

### Example: Copy data and transform with Azure Databricks hourly

In this scenario, you want to copy data from AWS S3 to Azure Blob storage and transform the data with Azure Databricks on an hourly schedule for 8 hours per day for 30 days.

The prices used in this example are hypothetical and aren't intended to imply actual exact pricing. Read/write and monitoring costs aren't shown since they're typically negligible and won't impact overall costs significantly. Activity runs are also rounded to the nearest 1000 in pricing calculator estimates.

#### Configuration

To accomplish the scenario, you need to create a pipeline with the following items:

1. One copy activity with an input dataset for the data to be copied from AWS S3, and an output dataset for the data on Azure storage.
1. One Azure Databricks activity for the data transformation.
1. One scheduled trigger to execute the pipeline every hour. When you want to run a pipeline, you can either [trigger it immediately or schedule it](<../../04_Core_Concepts/concepts_pipeline_execution_triggers/_index.md>). In addition to the pipeline itself, each trigger instance counts as a single Activity run.

#### Cost estimation

Refer to the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/) and flow using the following steps:

1. If both the source and sink don't use Azure managed VNET, go to Step 2.
1. If both the source and sink don't use self-hosted IR, orchestration and execution are calculated using Azure IR.
1. We only use the copy activity and an external activity here. It doesn't use the data flow activity, so the total cost equals the sum of the costs for orchestration and execution.

Estimated pricing for a month (8 hours per day for 30 days):

|Types  |Calculation  |
|---------|---------|
|**Orchestration** (activity run counts in thousands)     |3 activity runs per execution (1 for trigger run, 2 for activity runs).<br>Activity run counts/month = 3 * 8 * 30 = **720**.<br>Activity run counts in thousand/month = **1** |
|**Execution**     |1. Data integration unit (DIU) hours:<br>&nbsp;&nbsp;&nbsp;• DIU hours **per execution** = 10 min<br>&nbsp;&nbsp;&nbsp;• Default DIU setting = 4<br>&nbsp;&nbsp;&nbsp;• DIU hours/month = (10 min / 60 min) * 4 * 8 * 30 = **160**<br><br>2. External pipeline activity execution hours:<br>&nbsp;&nbsp;&nbsp;• Per execution time: 10 min<br>&nbsp;&nbsp;&nbsp;• External pipeline activity execution hours = (10 min / 60 min) * 8 * 30 = **40** |

#### Pricing calculator example

Total scenario pricing for 30 days: $41.01

![Screenshot of the Azure pricing calculator showing the cost estimation for this scenario.](<../../_media/pricing_calculator_scenario_1_14a691.png>)

### Example: Using mapping data flow debug for a normal workday

This example shows mapping data flow debug costs for a typical workday for a data engineer. The prices used in the following example are hypothetical and aren't intended to imply exact actual pricing. Read/write and monitoring costs aren't shown since they're typically negligible and won't impact overall costs significantly. Activity runs are also rounded to the nearest 1000 in pricing calculator estimates.

#### Azure Data Factory engineer

A data factory engineer is responsible for designing, building, and testing mapping data flows every day. The engineer logs into the Azure Data Factory Studio in the morning and enables the debug mode for data Flows. The default Time to Live (TTL) for debug sessions is 60 minutes. The engineer works throughout the day for 8 hours, so the debug session never expires. Therefore, the engineer's charges for the day are:

8 hours * 8 compute-optimized cores * $0.193 per hour per core = **$12.35**
