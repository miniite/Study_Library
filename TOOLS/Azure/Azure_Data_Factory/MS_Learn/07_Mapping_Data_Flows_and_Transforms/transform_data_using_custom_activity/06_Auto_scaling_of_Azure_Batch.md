---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_using_custom_activity/06_Auto_scaling_of_Azure_Batch"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-custom-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use custom activities in an Azure Data Factory or Azure Synapse Analytics pipeline - Auto-scaling of Azure Batch

[← Retrieve SecureString outputs](<05_Retrieve_SecureString_outputs.md>) · [overview ↑](<_index.md>) · section 6/6 of [Use custom activities in an Azure Data Factory or Azure Synapse Analytics pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to create custom activities by using .NET, and then use the activities in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-custom-activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-custom-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can also create an Azure Batch pool with **autoscale** feature. For example, you could create an Azure batch pool with 0 dedicated VMs and an autoscale formula based on the number of pending tasks.

The sample formula here achieves the following behavior: When the pool is initially created, it starts with 1 VM. $PendingTasks metric defines the number of tasks in running + active (queued) state. The formula finds the average number of pending tasks in the last 180 seconds and sets TargetDedicated accordingly. It ensures that TargetDedicated never goes beyond 25 VMs. So, as new tasks are submitted, pool automatically grows and as tasks complete, VMs become free one by one and the autoscaling shrinks those VMs. startingNumberOfVMs and maxNumberofVMs can be adjusted to your needs.

Autoscale formula:

```
startingNumberOfVMs = 1;
maxNumberofVMs = 25;
pendingTaskSamplePercent = $PendingTasks.GetSamplePercent(180 * TimeInterval_Second);
pendingTaskSamples = pendingTaskSamplePercent < 70 ? startingNumberOfVMs : avg($PendingTasks.GetSample(180 * TimeInterval_Second));
$TargetDedicated=min(maxNumberofVMs,pendingTaskSamples);
```

See [Automatically scale compute nodes in an Azure Batch pool](https://learn.microsoft.com/en-us/azure/data-factory/../batch/batch-automatic-scaling) for details.

If the pool is using the default [autoScaleEvaluationInterval](https://learn.microsoft.com/en-us/dotnet/api/azure.compute.batch.batchpool.autoscaleevaluationinterval), the Batch service could take 15-30 minutes to prepare the VM before running the custom activity. If the pool is using a different autoScaleEvaluationInterval, the Batch service could take autoScaleEvaluationInterval + 10 minutes.

## Related content

See the following articles that explain how to transform data in other ways:

* [Hive activity](<../transform_data_using_hadoop_hive.md>)
* [Pig activity](<../transform_data_using_hadoop_pig.md>)
* [MapReduce activity](<../transform_data_using_hadoop_map_reduce.md>)
* [Hadoop Streaming activity](<../transform_data_using_hadoop_streaming.md>)
* [Spark activity](<../transform_data_using_spark.md>)
* [Stored procedure activity](<../transform_data_using_stored_procedure.md>)
