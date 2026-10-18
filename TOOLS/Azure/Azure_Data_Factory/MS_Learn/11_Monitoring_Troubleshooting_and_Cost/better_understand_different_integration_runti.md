---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/better_understand_different_integration_runti"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/better-understand-different-integration-runtime-charges"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Examples for better understanding pricing model under different integration runtime types

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/better-understand-different-integration-runtime-charges)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about pricing model under different integration runtime types from some examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/better-understand-different-integration-runtime-charges](https://learn.microsoft.com/en-us/azure/data-factory/better-understand-different-integration-runtime-charges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

In this article, we'll illustrate the pricing model using different integration runtime through some concrete examples. These examples only focus on copy activity, pipeline activity and external activity running on the integration runtime. It doesn't involve charges for Data Factory Pipeline Orchestration, Data Factory Operations and Data Factory Operations. For all pricing details, see [Data Pipeline Pricing and FAQ](https://learn.microsoft.com/en-us/azure/data-factory/pricing-concepts).

The integration runtime, which is serverless in Azure and self-hosted in hybrid scenarios, provides the compute resources used to execute the activities in a pipeline. Integration runtime charges are prorated by the minute and rounded up.

> **Note**
> The prices used in this example below are hypothetical and are not intended to imply actual pricing.

## Azure integration runtime

**Example 1: If there are 6 copy activities executed sequentially. 4 DIUs are used for the first 2 copy activities and the execution time of each is 40 seconds. The other 4 choose using 8 DIUs and the execution time of each is 1 minute and 20 seconds.**

In this example, the execution time of the first 2 activities is both rounded up to 1 minute each. The other 4 are all rounded up to 2 minutes each. 

![Screenshot of calculation formula for Azure integration runtime example 1.](<../_media/azure_integration_runtime_example_1_338e5f.png>)

**Example 2: If there are 50 copy activities triggered by Foreach. 4 DIUs are used for each copy activity, and each executes for 40 seconds. The parallel is configured as 50 in Foreach.**

In this example, the execution time of each copy activity is rounded up to 1 minute. Although the 50 copy activities run in parallel, they use different computes. So they're charged independently. 

![Screenshot of calculation formula for Azure integration runtime example 2.](<../_media/azure_integration_runtime_example_2_ec7d2d.png>)

**Example 3: If there are 6 HDInsight activities triggered by Foreach. The execution time of each is 9 minutes and 40 seconds. The parallel is configured as 50 in Foreach.**

In this example, the execution time of each HDInsight activity is rounded up to 10 minutes. Although the 6 HDInsight activities run in parallel, they use different computes. So they're charged independently. 

![Screenshot of calculation formula for Azure integration runtime example 3.](<../_media/azure_integration_runtime_example_3_004813.png>)

## Azure integration runtime with managed virtual network enabled

**Example 1: If there are 6 copy activities executed sequentially. 4 DIUs are used for each copy activity and the execution time of each is 40 seconds. Assume the queue time is 1 minute and no TTL enabled.**

In this example, the execution time and queue time totally are rounded up to 2 minutes. As no TTL is enabled, every copy activity has a queue time. The price for copy activity using Azure integration runtime with managed virtual network enabled is $0.25 /DIU-hour.

![Screenshot of calculation formula for Azure integration runtime with managed virtual network example 1.](<../_media/vnet_integration_runtime_example_1_4d21b7.png>)

**Example 2: If there are 6 copy activities executed sequentially. 4 DIUs are reserved for copy activity and the execution time of each is 40 seconds. Assume the queue time is 1 minute and TTL is 5 minutes.**

As the compute is reserved, the 6 copy activities aren't rounded up independently and are charged together. And TTL is enabled, so only the first copy activity has queue time. 

![Screenshot of calculation formula for Azure integration runtime with managed virtual network example 2.](<../_media/vnet_integration_runtime_example_2_1908e1.png>)

**Example 3: If there are 6 HDInsight activities triggered by Foreach. The execution time of each is 9 minutes and 40 seconds. The parallel is configured as 50 in Foreach. Compute size is 1. TTL is 30 minutes.**

In this example, the execution time of each HDInsight activity is rounded up to 10 minutes. As the 6 HDInsight activities run in parallel and within the concurrency limitation (800), they're only charged once. 

![Screenshot of calculation formula for Azure integration runtime with managed virtual network example 3.](<../_media/vnet_integration_runtime_example_3_67bcce.png>)

## Self-hosted integration runtime

**Example 1: If there are 6 copy activities executed sequentially. The execution time of each is 40 seconds.**

In this example, the execution time of each copy activity is rounded up to 1 minute each. 

![Screenshot of calculation formula for Self-hosted integration runtime example 1.](<../_media/self_hosted_integration_runtime_example_e11aea.png>)

**Example 2: If there are 50 copy activities triggered by Foreach. The execution time of each is 40 seconds. The parallel is configured as 50 in Foreach.**

In this example, the execution time of each copy activity is rounded up to 1 minute. Although the 50 copy activities run in parallel, they're charged independently.

![Screenshot of calculation formula for Self-hosted integration runtime example 2.](<../_media/self_hosted_integration_runtime_example_2f92bb.png>)

**Example 3: If there are 6 HDInsight activities triggered by Foreach. The execution time of each is 9 minutes and 40 seconds. The parallel is configured as 50 in Foreach.**

In this example, the execution time of each HDInsight activity is rounded up to 10 minutes. Although the 6 HDInsight activities run in parallel, they're charged independently.

![Screenshot of calculation formula for Self-hosted integration runtime example 3.](<../_media/self_hosted_integration_runtime_example_02f8ea.png>)

## Related content

Now that you understand the pricing for Azure Data Factory, you can get started!

- [Create a data factory by using the Azure Data Factory UI](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal)
