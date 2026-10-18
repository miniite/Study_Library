---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/data_migration_guidance_hdfs_azure_storage/03_Solution_architecture"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-hdfs-azure-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Data Factory to migrate data from an on-premises Hadoop cluster to Azure Storage - Solution architecture

[← Resilience](<02_Resilience.md>) · [Implementation best practices →](<04_Implementation_best_practices.md>) · section 3/4 of [Use Azure Data Factory to migrate data from an on-premises Hadoop cluster to Azure Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use Azure Data Factory to migrate data from on-premises Hadoop cluster to Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-hdfs-azure-storage](https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-hdfs-azure-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This image depicts migrating data over the public internet:

![Diagram that shows the solution architecture for migrating data over a public network](<../../_media/solution_architecture_public_network_566eff.png>)

- In this architecture, data is transferred securely by using HTTPS over the public internet. 
- We recommend using Data Factory DistCp mode in a public network environment. You can take advantage of a powerful existing cluster to achieve the best copy throughput. You also get the benefit of flexible scheduling and unified monitoring experience from Data Factory.
- For this architecture, you must install the Data Factory self-hosted integration runtime on a Windows machine behind a corporate firewall to submit the DistCp command to your Hadoop cluster and to monitor the copy status. Because the machine isn't the engine that will move data (for control purpose only), the capacity of the machine doesn't affect the throughput of data movement.
- Existing parameters from the DistCp command are supported.

This image depicts migrating data over a private link: 

![Diagram that shows the solution architecture for migrating data over a private network](<../../_media/solution_architecture_private_network_8f00f5.png>)

- In this architecture, data is migrated over a private peering link via Azure ExpressRoute. Data never traverses over the public internet.
- The DistCp tool doesn't support ExpressRoute private peering with an Azure Storage virtual network endpoint. We recommend that you use Data Factory's native capability via the integration runtime to migrate the data.
- For this architecture, you must install the Data Factory self-hosted integration runtime on a Windows VM in your Azure virtual network. You can manually scale up your VM or scale out to multiple VMs to fully utilize your network and storage IOPS or bandwidth.
- The recommended configuration to start with for each Azure VM (with the Data Factory self-hosted integration runtime installed) is Standard_D32s_v3 with a 32 vCPU and 128 GB of memory. You can monitor the CPU and memory usage of the VM during data migration to see whether you need to scale up the VM for better performance or to scale down the VM to reduce cost.
- You can also scale out by associating up to four VM nodes with a single self-hosted integration runtime. A single copy job running against a self-hosted integration runtime automatically partitions the file set and makes use of all VM nodes to copy the files in parallel. For high availability, we recommend that you start with two VM nodes to avoid a single-point-of-failure scenario during data migration.
- When you use this architecture, initial snapshot data migration and delta data migration are available to you.
