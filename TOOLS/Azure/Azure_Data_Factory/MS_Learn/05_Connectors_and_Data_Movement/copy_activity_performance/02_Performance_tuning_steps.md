---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_performance/02_Performance_tuning_steps"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy activity performance and scalability guide - Performance tuning steps

[← Copy performance and scalability achievable using Azure Data Factory and Synapse pipelines](<01_Copy_performance_and_scalability_a.md>) · [Copy performance optimization features →](<03_Copy_performance_optimization_feat.md>) · section 2/3 of [Copy activity performance and scalability guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about key factors that affect the performance of data movement in Azure Data Factory and Azure Synapse Analytics pipelines when you use the copy activity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Take the following steps to tune the performance of your service with the copy activity:

1. **Pick up a test dataset and establish a baseline.**

    During development, test your pipeline by using the copy activity against a representative data sample. The dataset you choose should represent your typical data patterns along the following attributes:

    * Folder structure
    * File pattern
    * Data schema

    And your dataset should be large enough to evaluate copy performance. A good size takes at least 10 minutes for copy activity to complete. Collect execution details and performance characteristics following [copy activity monitoring](<../copy_activity_monitoring/_index.md>).

2. **How to maximize performance of a single copy activity**:

    We recommend you to first maximize performance using a single copy activity.

    * **If the copy activity is being executed on an _Azure_ integration runtime:**

        Start with default values for [Data Integration Units (DIU)](#data-integration-units) and [parallel copy](#parallel-copy) settings.

    * **If the copy activity is being executed on a _self-hosted_ integration runtime:**

        We recommend that you use a dedicated machine to host IR. The machine should be separate from the server hosting the data store. Start with default values for [parallel copy](#parallel-copy) setting and using a single node for the self-hosted IR.

    Conduct a performance test run. Take a note of the performance achieved. Include the actual values used, such as DIUs and parallel copies. Refer to [copy activity monitoring](<../copy_activity_monitoring/_index.md>) on how to collect run results and performance settings used. Learn how to [troubleshoot copy activity performance](<../copy_activity_performance_troubleshooting/_index.md>) to identify and resolve the bottleneck.

    Iterate to conduct more performance test runs following the troubleshooting and tuning guidance. Once single copy activity runs can't achieve better throughput, consider whether to maximize aggregate throughput by running multiple copies concurrently. This option is discussed in the next numbered bullet.

3. **How to maximize aggregate throughput by running multiple copies concurrently:**

    By now you have maximized the performance of a single copy activity. If you haven't yet achieved the throughput upper limits of your environment, you can run multiple copy activities in parallel. You can run in parallel by using control flow constructs. One such construct is the [For Each loop](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_for_each_activity/_index.md>). For more information, see the following articles about solution templates:

    * [Copy files from multiple containers](<../../13_Authoring_Deployment_and_Scenarios/solution_template_copy_files_multiple_contain.md>)
    * [Migrate data from Amazon S3 to ADLS Gen2](<../../13_Authoring_Deployment_and_Scenarios/solution_template_migration_s3_azure/_index.md>)
    * [Bulk copy with a control table](<../../13_Authoring_Deployment_and_Scenarios/solution_template_bulk_copy_with_control_tabl.md>)

4. **Expand the configuration to your entire dataset.**

    When you're satisfied with the execution results and performance, you can expand the definition and pipeline to cover your entire dataset.

## Troubleshoot copy activity performance

Follow the [Performance tuning steps](#performance-tuning-steps) to plan and conduct performance test for your scenario. And learn how to troubleshoot each copy activity run's performance issue from [Troubleshoot copy activity performance](<../copy_activity_performance_troubleshooting/_index.md>).
