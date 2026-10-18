---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center/sap_change_data_capture_shir_preparation"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-shir-preparation"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a self-hosted integration runtime for the SAP CDC connector

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-shir-preparation)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and set up a self-hosted integration runtime for the SAP change data capture (CDC) connector in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-shir-preparation](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-shir-preparation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Learn how to create and set up a self-hosted integration runtime for the SAP CDC connector in Azure Data Factory.

To prepare a self-hosted integration runtime to use with the SAP CDC connector, complete the steps that are described in the following sections.

## Create and set up a self-hosted integration runtime

In Azure Data Factory Studio, [create and configure a self-hosted integration runtime](<../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>). You can download the latest version of the private [self-hosted integration runtime](https://www.microsoft.com/download/details.aspx?id=39717). The download version has improved performance and detailed error messages. Install the runtime on your on-premises computer or on a virtual machine (VM).

The more CPU cores you have on the computer running the self-hosted integration runtime, the higher your data extraction throughput is. For example, an internal test achieved a higher than 12-MB/s throughput when running parallel extractions on a self-hosted integration runtime computer that has 16 CPU cores.

> **Note**
> If you want to use shared self hosted integration runtime from another Data Factory, you need to make sure your Data Factory is in the same region of another Data Factory. What is more, your Data Flow integration runtime need to be configured to "Auto Resolve" or the same region of your Data Factory. 

## Download and install the SAP .NET connector

Download the latest [64-bit SAP .NET Connector (SAP NCo 3.0)](https://support.sap.com/en/product/connectors/msnet.html) and install it on the computer running the self-hosted integration runtime. During installation, in the **Optional setup steps** dialog, select **Install assemblies to GAC**, and then select **Next**.

![Screenshot of the SAP .NET Connector 3.0 installation dialog.](<../_media/sap_cdc_net_connector_installation_bf7e88.png>)

## Add a network security rule

Add a network security rule on your SAP systems so that your self-hosted integration runtime computer can connect to them. If your SAP system is on an Azure VM, to add the rule:

1. Set **Source IP addresses/CIDR ranges** to your self-hosted integration runtime machine IP address.

1. Set **Destination port ranges** to **3200,3300**.  For example:

   ![Screenshot of the Azure portal networking configuration to add network security rules for your runtime to connect to your SAP systems.](<../_media/sap_cdc_add_network_security_rule_b184d8.png>)

## Test connectivity

On the computer running your self-hosted integration runtime, run the following PowerShell cmdlet to ensure that it can connect to your SAP systems:

```powershell
Test-NetConnection <SAP system IP address> -port 3300 
```

![Screenshot of the PowerShell cmdlet to test the connection to your SAP systems.](<../_media/sap_cdc_powershell_test_connection_5d75dc.png>)

## Edit hosts files

Edit the hosts file on the computer running your self-hosted integration runtime to add your SAP IP addresses to your server names.

On the computer running your self-hosted integration runtime, edit *C:\Windows\System32\drivers\etc\hosts* to add mappings of your SAP system IP addresses to your server names.  For example:

```ini
# SAP ECC 
xxx.xxx.xxx.xxx sapecc01 
# SAP BW 
yyy.yyy.yyy.yyy sapbw01 
# SAP SLT 
zzz.zzz.zzz.zzz sapnw01 
```

## Related content

[Set up an SAP CDC linked service and source dataset](<sap_change_data_capture_prepare_linked_servic.md>)
