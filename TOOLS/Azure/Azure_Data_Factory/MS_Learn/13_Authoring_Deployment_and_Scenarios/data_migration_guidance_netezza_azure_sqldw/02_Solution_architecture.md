---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/data_migration_guidance_netezza_azure_sqldw/02_Solution_architecture"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-netezza-azure-sqldw"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Data Factory to migrate data from an on-premises Netezza server to Azure - Solution architecture

[← Performance](<01_Performance.md>) · [Implement best practices →](<03_Implement_best_practices.md>) · section 2/4 of [Use Azure Data Factory to migrate data from an on-premises Netezza server to Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use Azure Data Factory to migrate data from an on-premises Netezza server to Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-netezza-azure-sqldw](https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-netezza-azure-sqldw); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section discusses two ways to migrate your data.

### Migrate data over the public internet

![Migrate data over the public internet](<../../_media/solution_architecture_public_network_ed7969.png>)

The preceding diagram can be interpreted as follows:

- In this architecture, you transfer data securely by using HTTPS over the public internet.

- To achieve this architecture, you need to install the Azure Data Factory integration runtime (self-hosted) on a Windows machine behind a corporate firewall. Make sure that this integration runtime can directly access the Netezza server. To fully use your network and data stores bandwidth to copy data, you can manually scale up your machine or scale out to multiple machines.

- By using this architecture, you can migrate both initial snapshot data and delta data.

### Migrate data over a private network 

![Migrate data over a private network](<../../_media/solution_architecture_private_network_cd93a6.png>)

The preceding diagram can be interpreted as follows:

- In this architecture, you migrate data over a private peering link via Azure Express Route, and data never traverses over the public internet. 

- To achieve this architecture, you need to install the Azure Data Factory integration runtime (self-hosted) on a Windows virtual machine (VM) within your Azure virtual network. To fully use your network and data stores bandwidth to copy data, you can manually scale up your VM or scale out to multiple VMs.

- By using this architecture, you can migrate both initial snapshot data and delta data.
