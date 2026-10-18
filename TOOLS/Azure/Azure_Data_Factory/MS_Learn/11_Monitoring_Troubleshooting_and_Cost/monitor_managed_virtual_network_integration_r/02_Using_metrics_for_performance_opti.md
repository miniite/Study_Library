---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/monitor_managed_virtual_network_integration_r/02_Using_metrics_for_performance_opti"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/monitor-managed-virtual-network-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor an integration runtime within a managed virtual network - Using metrics for performance optimization

[← New metrics](<01_New_metrics.md>) · [overview ↑](<_index.md>) · section 2/2 of [Monitor an integration runtime within a managed virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how to monitor an integration runtime within an Azure Data Factory managed virtual network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/monitor-managed-virtual-network-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/monitor-managed-virtual-network-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By using the metrics, you can seamlessly track and assess the performance and robustness of your integration runtime within a managed virtual network. You can also uncover potential areas for continuous improvement by optimizing the compute settings and workflow to maximize efficiency.

To provide more clarity on the practical application of these metrics, here are a few example scenarios.

### Balanced

If you observe that capacity utilization is below 100 percent and the available capacity percentage is high, the compute resources that you reserved are being efficiently utilized.

If the waiting queue length remains consistently low or experiences occasional short spikes, we advise you to queue other activities until the capacity utilization reaches 100 percent. This approach helps ensure optimal utilization of resources and helps maintain a smooth workflow with minimal delays.

![Screenshot of a balanced scenario for an integration runtime within a managed virtual network.](<../../_media/monitor_managed_virtual_network_integrat_1ee6d7.png>)

### Performance oriented

If you observe that capacity utilization is consistently low, and the waiting queue length remains consistently low or experiences occasional short spikes, the compute resources that you reserved are higher than the demand for activities. 

In such cases, regardless of whether the available capacity percentage is high or low, we recommend that you reduce the allocated compute resources to lower your costs. By rightsizing the compute to match the workload requirements, you can optimize your resource utilization and save costs without compromising the efficiency of your operations.

![Screenshot of a performance-oriented scenario for an integration runtime within a managed virtual network.](<../../_media/monitor_managed_virtual_network_integrat_976691.png>)

### Cost oriented

If you notice that all metrics (including capacity utilization, available capacity percentage, and waiting queue length) are high, the compute resources that you reserved are likely insufficient for your activities. 

In this scenario, we recommend that you increase the allocated compute resources to reduce queue time. Adding more compute capacity helps ensure that your activities have sufficient resources to run efficiently, which minimizes any delays that a crowded queue causes.

![Screenshot of a cost-oriented scenario for an integration runtime within a managed virtual network.](<../../_media/monitor_managed_virtual_network_integrat_63be84.png>)

### Intermittent activity execution

If you notice that the Available Capacity Percentage fluctuates between low and high within a specific time period, it's likely due to the intermittent execution of your activities, where the Time-To-Live (TTL) period you have configured is shorter than the interval between your activities. This can have a significant impact on the performance of your workflow.
To address this issue, there are two possible solutions. First, you can queue more activities to maintain a consistent workload and utilize the available compute resources more effectively. By keeping the compute continuously engaged, you can avoid the warm-up time and achieve better performance.
Alternatively, you can consider enlarging the TTL period to align with the interval between your activities. This ensures that the compute resources remain available for a longer duration, reducing the frequency of warm-up periods and optimizing cost-efficiency.

By implementing either of these solutions, you can enhance the performance of your workflow, minimize cost implications, and ensure a smoother execution of your intermittent activities.

![Screenshot of an intermittent activity scenario for an integration runtime within a managed virtual network.](<../../_media/monitor_managed_virtual_network_integrat_df2139.png>)

## Related content

Advance to the following article to learn about managed virtual networks and managed private endpoints: [Azure Data Factory managed virtual network](<../../12_Security/managed_virtual_network_private_endpoint/_index.md>).
