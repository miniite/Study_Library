---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/data_access_strategies"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-access-strategies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data access strategies

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-access-strategies)

<!-- explainer:start -->
> **From Microsoft Learn** - Azure Data Factory now supports Static IP address ranges.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-access-strategies](https://learn.microsoft.com/en-us/azure/data-factory/data-access-strategies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

A vital security goal of an organization is to protect their data stores from random access over the internet, may it be an on-premises or a Cloud/ SaaS data store.

Typically a cloud data store controls access using the below mechanisms:
* Private Link from a Virtual Network to Private Endpoint enabled data sources
* Firewall rules that limit connectivity by IP address
* Authentication mechanisms that require users to prove their identity
* Authorization mechanisms that restrict users to specific actions and data

> **Tip**
> With the [introduction of Static IP address range](<azure_integration_runtime_ip_addresses.md>), you can now allowlist IP ranges for the particular Azure integration runtime region to ensure you don’t have to allow all Azure IP addresses in your cloud data stores. This way, you can restrict the IP addresses that are permitted to access the data stores.

> **Note**
> The IP address ranges are blocked for Azure Integration Runtime and are currently only used for Data Movement, pipeline and external activities. Dataflows and Azure Integration Runtime that enable Managed Virtual Network now don't use these IP ranges.

This should work in many scenarios, and we do understand that a unique Static IP address per integration runtime would be desirable, but this wouldn't be possible using Azure Integration Runtime currently, which is serverless. If necessary, you can always set up a Self-hosted Integration Runtime and use your Static IP with it.

## Data access strategies through Azure Data Factory

* **[Private Link](https://learn.microsoft.com/en-us/azure/data-factory/../private-link/private-link-overview)** - You can create an Azure Integration Runtime within Azure Data Factory Managed Virtual Network and it leverages private endpoints to securely connect to supported data stores. Traffic between Managed Virtual Network and data sources travels the Microsoft backbone network and isn't exposed to the public network.
* **[Trusted Service](https://learn.microsoft.com/en-us/azure/data-factory/../storage/common/storage-network-security#exceptions)** - Azure Storage (Blob, ADLS Gen2) and Azure Key Vault support firewall configuration that enables select trusted Azure platform services to access them securely. Trusted Services enforces Managed Identity authentication, which ensures no other data factory can connect to this storage unless approved to do so using it's managed identity. 

> **Note**
> Below scenarios aren't in the trusted services list:
> 1. Using a self-hosted integration runtime or SSIS integration runtime
> 2. Using any of the following activity types:
     >     - Webhook
     >     - Custom
     >     - Azure Function
> 3. Using any of the following connectors:
     >     - AzureBatch
     >     - AzureFunction
     >     - AzureFile
     >     - OData

> **Note**
> Resource instance network rules for Azure Storage is not supported by user managed environment such as self-hosted integration runtime and SSIS integration runtime.

* **Unique Static IP** - You'll need to set up a self-hosted integration runtime to get a Static IP for Data Factory connectors. This mechanism ensures you can block access from all other IP addresses.
* **[Static IP range](<azure_integration_runtime_ip_addresses.md>)** - You can use Azure Integration Runtime's IP addresses to allowlist it in your storage (say S3, Salesforce, etc.). It certainly restricts IP addresses that can connect to the data stores but also relies on Authentication/ Authorization rules.
* **[Service Tag](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/service-tags-overview)** - A service tag represents a group of IP address prefixes from a given Azure service (like Azure Data Factory). Microsoft manages the address prefixes encompassed by the service tag and automatically updates the service tag as addresses change, minimizing the complexity of frequent updates to network security rules. It's useful when filtering data access on IaaS hosted data stores in Virtual Network.
* **Allow Azure Services** - Some services lets you allow all Azure services to connect to it in case you choose this option.

For more information about supported network security mechanisms on data stores in Azure Integration Runtime and Self-hosted Integration Runtime, see below two tables.
* **Azure Integration Runtime**

   | Data Stores                  | Supported Network Security Mechanism on Data Stores | Private Link     | Trusted Service     | Static IP range | Service Tags | Allow Azure Services |
    |------------------------------|-------------------------------------------------------------|---------------------|-----------------|--------------|----------------------|-----------------|
    | Azure PaaS Data stores       | Azure Cosmos DB                                     | Yes              | -                   | Yes             | -            | Yes                  |
    |                              | Azure Data Explorer                                 | -                | -                   | Yes*            | Yes*         | -                    |
    |                              | Azure Data Lake Gen1                                | -                | -                   | Yes             | -            | Yes                  |
    |                              | Azure Database for MariaDB, MySQL, PostgreSQL       | -                | -                   | Yes             | -            | Yes                  |
    |                              | Azure Files                                  | Yes              | -                   | Yes             | -            | .                    |
    |                              | Azure Blob storage and ADLS Gen2                     | Yes              | Yes (MSI auth only) | Yes             | -            | .                    |
    |                              | Azure SQL DB,  Azure Synapse Analytics), SQL   Ml  | Yes (only Azure SQL DB/DW)        | -                   | Yes             | -            | Yes                  |
    |                              | Azure Key Vault (for fetching secrets/   connection string) | yes      | Yes                 | Yes             | -            | -                    |
    | Other PaaS/ SaaS Data stores | AWS   S3, SalesForce, Google Cloud Storage, etc.    | -                | -                   | Yes             | -            | -                    |
    |                               | Snowflake                                         |   Yes             |   -                 | Yes             | -         | -                         |
    | Azure IaaS                   | SQL Server, Oracle,   etc.                          | -                | -                   | Yes             | Yes          | -                    |
    | On-premises IaaS              | SQL Server, Oracle,   etc.                          | -                | -                   | Yes             | -            | - 
    
    
    **Applicable only when Azure Data Explorer is virtual network injected, and IP range can be applied on NSG/ Firewall.*

* **Self-hosted Integration Runtime (in VNet/on-premises)**

    | Data   Stores                  | Supported Network   Security Mechanism on Data Stores         | Static IP | Trusted   Services  |
    |--------------------------------|---------------------------------------------------------------|-----------|---------------------|
    | Azure PaaS   Data stores       | Azure Cosmos DB                                               | Yes       | -                   |
    |                                | Azure Data Explorer                                           | -         | -                   |
    |                                | Azure Data Lake Gen1                                          | Yes       | -                   |
    |                                | Azure Database for   MariaDB, MySQL, PostgreSQL               | Yes       | -                   |
    |                                | Azure Files                                            | Yes       | -                   |
    |                                | Azure Blob storage and ADLS Gen2                             | Yes       | - |
    |                                | Azure SQL DB, Azure Synapse Analytics), SQL   Ml          | Yes       | -                   |
    |                                | Azure Key Vault (for   fetching secrets/   connection string) | Yes       | -                 |
    | Other PaaS/   SaaS Data stores | AWS   S3, SalesForce, Google Cloud Storage, etc.              | Yes       | -                   |
    | Azure laaS                     | SQL Server,   Oracle,   etc.                                  | Yes       | -                   |
    | On-premises   laaS              | SQL Server,   Oracle,   etc.                                  | Yes       | -                   |

## Related content

For more information, see the following related articles:
* [Supported data stores](<../05_Connectors_and_Data_Movement/copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>)
* [Azure Key Vault ‘Trusted Services’](https://learn.microsoft.com/en-us/azure/key-vault/general/overview-vnet-service-endpoints#trusted-services)
* [Azure Storage ‘Trusted Microsoft Services’](https://learn.microsoft.com/en-us/azure/data-factory/../storage/common/storage-network-security-trusted-azure-services#trusted-microsoft-services)
* [Managed identity for Data Factory](<data_factory_service_identity/_index.md>)
