---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/data_movement_security_considerations/02_Hybrid_scenarios"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-movement-security-considerations"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Security considerations for data movement in Azure Data Factory - Hybrid scenarios

[← Cloud scenarios](<01_Cloud_scenarios.md>) · [Frequently asked questions →](<03_Frequently_asked_questions.md>) · section 2/3 of [Security considerations for data movement in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Describes basic security infrastructure that data movement services in Azure Data Factory use to help secure your data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-movement-security-considerations](https://learn.microsoft.com/en-us/azure/data-factory/data-movement-security-considerations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Hybrid scenarios require self-hosted integration runtime to be installed in an on-premises network, inside a virtual network (Azure), or inside a virtual private cloud (Amazon). The self-hosted integration runtime must be able to access the local data stores. For more information about self-hosted integration runtime, see [How to create and configure self-hosted integration runtime](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>). 

![self-hosted integration runtime channels](<../../_media/data_management_gateway_channels_5a735e.png>)

The command channel allows communication between data movement services in Data Factory and self-hosted integration runtime. The communication contains information related to the activity. The data channel is used for transferring data between on-premises data stores and cloud data stores.    

### On-premises data store credentials

The credentials can be stored within data factory or be [referenced by data factory](<../store_credentials_in_key_vault.md>) during the runtime from Azure Key Vault. If storing credentials within data factory, it is always stored encrypted on the self-hosted integration runtime. 

   - **Store credentials locally**. If you directly use the **Set-AzDataFactoryV2LinkedService** cmdlet with the connection strings and credentials inline in the JSON, the linked service is encrypted and stored on self-hosted integration runtime.  In this case the credentials flow through Azure backend service, which is extremely secure, to the self-hosted integration machine where it is finally encrypted and stored. The self-hosted integration runtime uses Windows [DPAPI](https://learn.microsoft.com/en-us/previous-versions/ms995355(v=msdn.10)) to encrypt the sensitive data and credential information.

   - **Store credentials in Azure Key Vault**. You can also store the data store's credential in [Azure Key Vault](https://azure.microsoft.com/services/key-vault/). Data Factory retrieves the credential during the execution of an activity. For more information, see [Store credential in Azure Key Vault](<../store_credentials_in_key_vault.md>).

   - **Store credentials locally without flowing the credentials through Azure backend to the self-hosted integration runtime**. If you want to encrypt and store credentials locally on the self-hosted integration runtime without having to flow the credentials through data factory backend, follow the steps in [Encrypt credentials for on-premises data stores in Azure Data Factory](<../encrypt_credentials_self_hosted_integration_r.md>). All connectors support this option. The self-hosted integration runtime uses Windows [DPAPI](https://learn.microsoft.com/en-us/previous-versions/ms995355(v=msdn.10)) to encrypt the sensitive data and credential information. 

   - Use the **New-AzDataFactoryV2LinkedServiceEncryptedCredential** cmdlet to encrypt linked service credentials and sensitive details in the linked service. You can then use the JSON returned (with the **EncryptedCredential** element in the connection string) to create a linked service by using the **Set-AzDataFactoryV2LinkedService** cmdlet.  

#### Ports used when encrypting linked service on self-hosted integration runtime

By default, when remote access from intranet is enabled, PowerShell uses port 8060 on the machine with self-hosted integration runtime for secure communication. If necessary, this port can be changed from the Integration Runtime Configuration Manager on the Settings tab:

![Integration Runtime Configuration Manager's Settings tab](<../../_media/integration_runtime_configuration_manage_21f6bf.png>)

![HTTPS port for the gateway](<../../_media/https_port_for_gateway_49ddc0.png>)

### Encryption in transit

All data transfers are via secure channel HTTPS and TLS over TCP to prevent man-in-the-middle attacks during communication with Azure services.

You can also use [IPsec VPN](https://learn.microsoft.com/en-us/azure/data-factory/../vpn-gateway/vpn-gateway-about-vpn-devices) or [Azure ExpressRoute](https://learn.microsoft.com/en-us/azure/data-factory/../expressroute/expressroute-introduction) to further secure the communication channel between your on-premises network and Azure.

Azure Virtual Network is a logical representation of your network in the cloud. You can connect an on-premises network to your virtual network by setting up IPsec VPN (site-to-site) or ExpressRoute (private peering).

The following table summarizes the network and self-hosted integration runtime configuration recommendations based on different combinations of source and destination locations for hybrid data movement.

| Source      | Destination                              | Network configuration                    | Integration runtime setup                |
| ----------- | ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| On-premises | Virtual machines and cloud services deployed in virtual networks | IPsec VPN (point-to-site or site-to-site) | The self-hosted integration runtime should be installed on an Azure virtual machine in the virtual network.  |
| On-premises | Virtual machines and cloud services deployed in virtual networks | ExpressRoute (private peering)           | The self-hosted integration runtime should be installed on an Azure virtual machine in the virtual network.  |
| On-premises | Azure-based services that have a public endpoint | ExpressRoute (Microsoft peering)            | The self-hosted integration runtime can be installed on-premises or on an Azure virtual machine. |

The following images show the use of self-hosted integration runtime for moving data between an on-premises database and Azure services by using ExpressRoute and IPsec VPN (with Azure Virtual Network):

#### Express Route

![Use ExpressRoute with gateway](<../../_media/express_route_for_gateway_9006f5.png>) 

#### IPsec VPN

![IPsec VPN with gateway](<../../_media/ipsec_vpn_for_gateway_d5e79f.png>)

### Firewall configurations and allow list setting up for IP addresses

> **Note**
> You might have to manage ports or set up allow list for domains at the corporate firewall level as required by the respective data sources. This table only uses Azure SQL Database, Azure Synapse Analytics, and Azure Data Lake Store as examples.

> **Note**
> For details about data access strategies through Azure Data Factory, see [this article](<../data_access_strategies.md#data-access-strategies-through-azure-data-factory>).

#### Firewall requirements for on-premises/private network

In an enterprise, a corporate firewall runs on the central router of the organization. Windows Firewall runs as a daemon on the local machine in which the self-hosted integration runtime is installed. 

The following table provides outbound port and domain requirements for corporate firewalls:

| Domain names                  | Outbound ports | Description                              |
| ----------------------------- | -------------- | ---------------------------------------- |
| `*.servicebus.windows.net`    | 443            | Required by the self-hosted integration runtime for interactive authoring. |
| `{datafactory}.{region}.datafactory.azure.net`<br> or `*.frontend.clouddatahub.net` | 443            | Required by the self-hosted integration runtime to connect to the Data Factory service. <br>For new created Data Factory, please find the FQDN from your Self-hosted Integration Runtime key which is in format {datafactory}.{region}.datafactory.azure.net. For old Data factory, if you don't see the FQDN in your Self-hosted Integration key, please use *.frontend.clouddatahub.net instead. |
| `download.microsoft.com`    | 443            | Required by the self-hosted integration runtime for downloading the updates. If you have disabled auto-update, you can skip configuring this domain. |
| `*.core.windows.net`          | 443            | Used by the self-hosted integration runtime to connect to the Azure storage account when you use the [staged copy](<../../05_Connectors_and_Data_Movement/copy_activity_performance/03_Copy_performance_optimization_feat.md#staged-copy>) feature. |
| `*.database.windows.net`      | 1433           | Required only when you copy from or to Azure SQL Database or Azure Synapse Analytics and optional otherwise. Use the staged-copy feature to copy data to SQL Database or Azure Synapse Analytics without opening port 1433. |
| `*.azuredatalakestore.net`<br>`login.microsoftonline.com/<tenant>/oauth2/token`    | 443            | Required only when you copy from or to Azure Data Lake Store and optional otherwise. |

> **Note**
> You might have to manage ports or set up allow list for domains at the corporate firewall level as required by the respective data sources. This table only uses Azure SQL Database, Azure Synapse Analytics, and Azure Data Lake Store as examples.   

The following table provides inbound port requirements for Windows Firewall:

| Inbound ports | Description                              |
| ------------- | ---------------------------------------- |
| 8060 (TCP)    | Required by the PowerShell encryption cmdlet as described in [Encrypt credentials for on-premises data stores in Azure Data Factory](<../encrypt_credentials_self_hosted_integration_r.md>), and by the credential manager application to securely set credentials for on-premises data stores on the self-hosted integration runtime. |

![Gateway port requirements](<../../_media/gateway_port_requirements_9c1da7.png>) 

#### IP configurations and allow list setting up in data stores

Some data stores in the cloud also require that you allow the IP address of the machine accessing the store. Ensure that the IP address of the self-hosted integration runtime machine is allowed or configured in the firewall appropriately.

The following cloud data stores require that you allow the IP address of the self-hosted integration runtime machine. Some of these data stores, by default, might not require allow list.

* [Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/firewall-configure)
* [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/sql-data-warehouse/create-data-warehouse-portal)
* [Azure Data Lake Store](https://learn.microsoft.com/en-us/azure/data-factory/../data-lake-store/data-lake-store-secure-data#set-ip-address-range-for-data-access)
* [Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-configure-firewall)
* [Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/gsg/rs-gsg-authorize-cluster-access.html)
