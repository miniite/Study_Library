---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/16_Self_hosted_IR_connectivity_issues"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Self-hosted IR connectivity issues - Analyze the Netmon trace

[← Self-hosted IR connectivity issues - Connectivity issue between the self-hosted IR and your data factory or Azure Synapse instance or the self-hosted IR and the data source or sink](<15_Self_hosted_IR_connectivity_issues.md>) · [Self-hosted IR connectivity issues - Couldn't establish a trust relationship for the SSL/TLS secure channel →](<17_Self_hosted_IR_connectivity_issues.md>) · section 16/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Note**
> The following instructions apply to the Netmon trace. Because Netmon trace is currently out of support, you can use Wireshark for this purpose.

When you try to telnet **8.8.8.8 888** with the collected Netmon trace, you should see the trace in the following screenshots:

![Screenshot showing &quot;Could not open connection to the host on port 888&quot; error message.](<../../_media/netmon_trace_1_f74666.png>)

![Screenshot showing a description of the Netmon trace.](<../../_media/netmon_trace_2_2e5603.png>)
 

The preceding images show that you couldn't make a TCP connection to the **8.8.8.8** server side on port **888**, so you see two **SynReTransmit** additional packages there. Because source **SELF-HOST2** couldn't connect to **8.8.8.8** with the first package, it will keep trying to make the connection.

> **Tip**
> To make this connection, try the following solution:
> 1. Select **Load Filter** > **Standard Filter** > **Addresses** > **IPv4 Addresses**.
> 1. To apply the filter, enter **IPv4.Address == 8.8.8.8**, and then select **Apply**. You should then see the communication from the local machine to destination **8.8.8.8**.

![Screenshot showing filter addresses.](<../../_media/filter_addresses_1_0cf48b.png>)
        
![Screenshot showing more filter addresses.](<../../_media/filter_addresses_2_a1ec3b.png>)

Successful scenarios are shown in the following examples: 

- If you can telnet **8.8.8.8 53** without any issues, there's a successful TCP 3 handshake, and the session finishes with a TCP 4 handshake.

    ![Screenshot showing a successful connection scenario.](<../../_media/good_scenario_1_bba228.png>)
     
    ![Screenshot showing details of a successful connection scenario.](<../../_media/good_scenario_2_003f9d.png>)

- The preceding TCP 3 handshake produces the following workflow:

    ![Diagram of a TCP 3 handshake workflow.](<../../_media/tcp_3_handshake_workflow_88423c.png>)
 
- The TCP 4 handshake to finish the session is illustrated by the following workflows:

    ![Screenshot of TCP 4 handshake details.](<../../_media/tcp_4_handshake_81ae17.png>)

    ![Diagram of a TCP 4 handshake workflow.](<../../_media/tcp_4_handshake_workflow_ae8958.png>) 

#### Determine whether this notification affects you

This notification applies to the following scenarios:

##### Scenario 1: Outbound communication from a self-hosted integration runtime that's running on-premises behind a corporate firewall

How to determine whether you're affected:

- You *are not* affected if you're defining firewall rules based on fully qualified domain names (FQDNs) that use the approach described in [Set up a firewall configuration and allow list for IP addresses](<../../12_Security/data_movement_security_considerations/02_Hybrid_scenarios.md#firewall-configurations-and-allow-list-setting-up-for-ip-addresses>).

- You *are* affected if you're explicitly enabling the allow list for outbound IPs on your corporate firewall.

   If you're affected, notify your network infrastructure team to update your network configuration to use the latest data factory IP addresses. To download the latest IP addresses, go to [Discover service tags by using downloadable JSON files](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/service-tags-overview#discover-service-tags-by-using-downloadable-json-files).

##### Scenario 2: Outbound communication from a self-hosted integration runtime that's running on an Azure VM inside a customer-managed Azure virtual network

How to determine whether you're affected:

- Check to see whether you have any outbound network security group (NSG) rules in a private network that contains self-hosted integration runtime. If there are no outbound restrictions, you aren't affected.

- If you have outbound rule restrictions, check to see whether you're using service tags. If you're using service tags, you're not affected. There's no need to change or add anything, because the new IP range is under your existing service tags. 

  ![Screenshot of a destination check showing DataFactory as the destination.](<../../_media/destination_check_21449a.png>)

- You *are* affected if you're explicitly enabling the allow list for outbound IP addresses on your NSG rules setting on the Azure virtual network.

   If you're affected, notify your network infrastructure team to update the NSG rules on your Azure virtual network configuration to use the latest data factory IP addresses. To download the latest IP addresses, go to [Discover service tags by using downloadable JSON files](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/service-tags-overview#discover-service-tags-by-using-downloadable-json-files).

##### Scenario 3: Outbound communication from SSIS Integration Runtime in a customer-managed Azure virtual network

How to determine whether you're affected:

- Check to see whether you have any outbound NSG rules in a private network that contains SQL Server Integration Services (SSIS) Integration Runtime. If there are no outbound restrictions, you aren't affected.

- If you have outbound rule restrictions, check to see whether you're using service tags. If you're using service tags, you're not affected. There's no need to change or add anything because the new IP range is under your existing service tags.

- You *are* affected if you're explicitly enabling the allow list for outbound IP addresses on your NSG rules setting on the Azure virtual network.

  If you're affected, notify your network infrastructure team to update the NSG rules on your Azure virtual network configuration to use the latest data factory IP addresses. To download the latest IP addresses, go to [Discover service tags by using downloadable JSON files](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/service-tags-overview#discover-service-tags-by-using-downloadable-json-files).
