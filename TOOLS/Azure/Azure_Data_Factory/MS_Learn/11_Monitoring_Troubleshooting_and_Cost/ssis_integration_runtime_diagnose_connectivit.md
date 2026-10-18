---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/ssis_integration_runtime_diagnose_connectivit"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-diagnose-connectivity-faq"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the diagnose connectivity feature in the SSIS integration runtime

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-diagnose-connectivity-faq)

<!-- explainer:start -->
> **From Microsoft Learn** - Troubleshoot connection issues in the SSIS integration runtime by using the diagnose connectivity feature.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-diagnose-connectivity-faq](https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-diagnose-connectivity-faq); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

You might find connectivity problems while executing SQL Server Integration Services (SSIS) packages in the SSIS integration runtime. These problems occur especially if your SSIS integration runtime joins the Azure virtual network.

Troubleshoot connectivity problems by using the *diagnose connectivity* feature to test connections. The feature is located on the monitoring SSIS integration runtime page of the Azure Data Factory portal.

 ![Monitor page - diagnose connectivity](<../_media/ssis_monitor_diagnose_connectivity_7d3cd0.png>)

 ![Monitor page - test connection](<../_media/ssis_monitor_test_connection_f3634a.png>)

Use the following sections to learn about the most common errors that occur when you're testing connections. Each section describes the:

- Error code
- Error message
- Potential cause(s) of the error
- Recommended solution(s)

## Error code: InvalidInput

- **Error message**: "Please verify your input is correct."
- **Potential cause**: Your input is incorrect.
- **Recommendation**: Check your input.

## Error code: FirewallOrNetworkIssue

- **Error message**: "Please verify that this port is open on your firewall/server/NSG and the network is stable."
- **Potential causes:**
  - Your server doesn't open the port.
  - Your network security group is denied outbound traffic on the port.
  - Your NVA/Azure Firewall/on-premises firewall doesn't open the port.
- **Recommendations:**
  - Open the port on the server.
  - Update the network security group to allow outbound traffic on the port.
  - Open the port on the NVA/Azure Firewall/on-premises firewall.

## Error code: MisconfiguredDnsSettings

- **Error message**: "If you’re using your own DNS server in the VNet joined by your Azure-SSIS IR, verify that it can resolve your host name."
- **Potential causes:**
  -  There's a problem with your custom DNS.
  -  You aren't using a fully qualified domain name (FQDN) for your private host name.
- **Recommendations:**
  -  Fix your custom DNS problem to make sure it can resolve the host name.
  -  Use the FQDN. Azure-SSIS IR won't automatically append your own DNS suffix. For example, use **<your_private_server>.contoso.com** instead of **<your_private_server>**.

## Error code: ServerNotAllowRemoteConnection

- **Error message**: "Please verify that your server allows remote TCP connections through this port."
- **Potential causes:**
  -  Your server firewall doesn't allow remote TCP connections.
  -  Your server isn't online.
- **Recommendations:**
  -  Allow remote TCP connections on the server firewall.
  -  Start the server.
   
## Error code: MisconfiguredNsgSettings

- **Error message**: "Please verify that the NSG of your VNet allows outbound traffic through this port. If you’re using Azure ExpressRoute and or a UDR, please verify that this port is open on your firewall/server."
- **Potential causes:**
  -  Your network security group is denied outbound traffic on the port.
  -  Your NVA/Azure Firewall/on-premises firewall doesn't open the port.
- **Recommendation:**
  -  Update the network security group to allow outbound traffic on the port.
  -  Open the port on the NVA/Azure Firewall/on-premises firewall.

## Error code: GenericIssues

- **Error message**: "Test connection failed due to generic issues."
- **Potential cause**: The test connection encountered a general temporary problem.
- **Recommendation**: Retry the test connection later. If retrying doesn't help, contact the Azure Data Factory support team.

## Error code: PSPingExecutionTimeout

- **Error message**: "Test connection timeout, please try again later."
- **Potential cause**: Test connectivity timed out.
- **Recommendation**: Retry the test connection later. If retrying doesn't help, contact the Azure Data Factory support team.

## Error code: NetworkInstable

- **Error message**: "Test connection irregularly succeeded due to network instability."
- **Potential cause**: Transient network issue.
- **Recommendation**: Check whether the server or firewall network is stable.

## Related content

- [Migrate SSIS jobs with SSMS](<../08_Integration_Runtime_and_SSIS/how_to_migrate_ssis_job_ssms.md>)
- [Run SSIS packages in Azure with SSDT](<../08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_ssdt/_index.md>)
- [Schedule SSIS packages in Azure](<../08_Integration_Runtime_and_SSIS/how_to_schedule_azure_ssis_integration_runtim/_index.md>)
