---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_vertica/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-vertica"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Vertica using Azure Data Factory or Synapse Analytics - Prerequisites

[← Supported capabilities](<01_Supported_capabilities.md>) · [Create a linked service to Vertica using UI →](<03_Create_a_linked_service_to_Vertica.md>) · section 2/6 of [Copy data from Vertica using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to copy data from Vertica to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-vertica](https://learn.microsoft.com/en-us/azure/data-factory/connector-vertica); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your data store is located inside an on-premises network, an Azure virtual network, or Amazon Virtual Private Cloud, you need to configure a [self-hosted integration runtime](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>) to connect to it. If you use the version 2.0, your self-hosted integration runtime version should be 5.44.8984.1 or above.

For more information about the network security mechanisms and options supported by Data Factory, see [Data access strategies](<../../12_Security/data_access_strategies.md>).

### For version 1.0

If your data store is a managed cloud data service, you can use the Azure Integration Runtime. If the access is restricted to IPs that are approved in the firewall rules, you can add [Azure Integration Runtime IPs](<../../12_Security/azure_integration_runtime_ip_addresses.md>) to the allowlist.

 You can also use the [managed virtual network integration runtime](<../../03_Tutorials/tutorial_managed_virtual_network_on_premise_s/_index.md>) feature in Azure Data Factory to access the on-premises network without installing and configuring a self-hosted integration runtime.

### Install Vertica ODBC driver for the version 2.0

To use Vertica connector with version 2.0, install the Vertica ODBC driver on the machine running the self-hosted Integration runtime by following these steps:

1. Download the Vertica client setup for ODBC driver from [Client Drivers | OpenText™ Vertica™](https://www.vertica.com/download/vertica/client-drivers/). Take Windows system setup as an example:

   ![Screenshot of a Windows system setup example.](<../../_media/download_9a5bca.png>)  

1. Open the downloaded .exe to begin the installation process. 

   ![Screenshot of the installation process.](<../../_media/install_b26d7a.png>)

1. Select **ODBC driver** under Vertica Component List, then select **Next** to start the installation.

   ![Screenshot of selecting ODBC driver.](<../../_media/select_odbc_driver_f28119.png>)

1. After the installation process is successfully completed, you can go to  Start -> ODBC Data Source Administrator to confirm the successful installation.

   ![Screenshot of confirming the successful installation.](<../../_media/confirm_the_successful_installation_52ad2f.png>)

## Getting started

You can create a pipeline with copy activity using .NET SDK, Python SDK, Azure PowerShell, REST API, or Azure Resource Manager template. See [Copy activity tutorial](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>) for step-by-step instructions to create a pipeline with a copy activity.
