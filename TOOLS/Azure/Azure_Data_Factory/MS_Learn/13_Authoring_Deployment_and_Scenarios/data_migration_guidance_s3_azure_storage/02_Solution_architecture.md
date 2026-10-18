---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/data_migration_guidance_s3_azure_storage/02_Solution_architecture"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-s3-azure-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Data Factory to migrate data from Amazon S3 to Azure Storage - Solution architecture

[← Performance](<01_Performance.md>) · [Implementation best practices →](<03_Implementation_best_practices.md>) · section 2/3 of [Use Azure Data Factory to migrate data from Amazon S3 to Azure Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use Azure Data Factory to migrate data from Amazon S3 to Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-s3-azure-storage](https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-s3-azure-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Migrate data over public Internet:

![Diagram shows migration over the Internet by H T T P from an A W S S3 store through Azure Integration Runtime in A D F Azure to Azure Storage. The runtime has a control channel with Data Factory.](<../../_media/solution_architecture_public_network_d0029d.png>)

- In this architecture, data is transferred securely using HTTPS over public Internet. 
- Both the source Amazon S3 and the destination Azure Blob Storage or Azure Data Lake Storage Gen2 are configured to allow traffic from all network IP addresses.  Refer to the second architecture referenced later in this page on how you can restrict network access to specific IP range. 
- You can easily scale up the amount of horsepower in serverless manner to fully utilize your network and storage bandwidth so that you can get the best throughput for your environment. 
- Both initial snapshot migration and delta data migration can be achieved using this architecture. 

Migrate data over private link: 

![Diagram shows migration over a private peering connection from an A W S S3 store through self-hosted integration runtime on Azure virtual machines to V Net service endpoints to Azure Storage. The runtime has a control channel with Data Factory.](<../../_media/solution_architecture_private_network_7b8826.png>)

- In this architecture, data migration is done over a private peering link between AWS Direct Connect and Azure Express Route such that data never traverses over public Internet.  It requires use of AWS VPC and Azure Virtual network. 
- You need to install ADF self-hosted integration runtime on a Windows VM within your Azure virtual network to achieve this architecture.  You can manually scale up your self-hosted IR VMs or scale out to multiple VMs (up to four nodes) to fully utilize your network and storage IOPS/bandwidth. 
- Both initial snapshot data migration and delta data migration can be achieved using this architecture.
