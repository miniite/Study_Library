---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/15_Self_hosted_IR_connectivity_issues"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Self-hosted IR connectivity issues - Connectivity issue between the self-hosted IR and your data factory or Azure Synapse instance or the self-hosted IR and the data source or sink

[← Self-hosted IR connectivity issues - Error message: Self-hosted integration runtime node/logical self-hosted IR is in Inactive/ "Running (Limited)" state](<14_Self_hosted_IR_connectivity_issues.md>) · [Self-hosted IR connectivity issues - Analyze the Netmon trace →](<16_Self_hosted_IR_connectivity_issues.md>) · section 15/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To troubleshoot the network connectivity issue, you should know 
how to collect the network trace, understand how to use it, and [analyze the Microsoft Network Monitor (Netmon) trace](#analyze-the-netmon-trace) before applying the Netmon Tools in real cases from the self-hosted IR.

- **Symptoms**  

    You might occasionally need to troubleshoot certain connectivity issues between the self-hosted IR and your data factory or Azure Synapse instance, as shown in the following screenshot, or between the self-hosted IR and the data source or sink. 
    
    ![Screenshot of a &quot;Processed HTTP request failed&quot; message](<../../_media/http_request_error_8aba4b.png>)
    
    In either instance, you might encounter the following errors:
    
    * "Copy failed with error:Type=Microsoft.DataTransfer.Common.Shared.HybridDeliveryException,Message=Cannot connect to SQL Server: 'IP address'"
    
    * "One or more errors occurred. An error occurred while sending the request. The underlying connection was closed: An unexpected error occurred on a receive. Unable to read data from the transport connection: An existing connection was forcibly closed by the remote host. An existing connection was forcibly closed by the remote host Activity ID."
    
- **Resolution**  

    When you encounter the preceding errors, troubleshoot them by following the instructions in this section.
    
    - Collect a Netmon trace for analysis: 
    
        1. You can set the filter to see a reset from the server to the client side. In the following example screenshot, you can see that the server side is the Data Factory server.
    
            ![Screenshot of the Data factory server.](<../../_media/data_factory_server_617815.png>)
    
        1. When you get the reset package, you can find the conversation by following Transmission Control Protocol (TCP).
    
            ![Screenshot of the TCP conversation.](<../../_media/find_conversation_1a0311.png>)
    
        1. Get the conversation between the client and the Data Factory server by removing the filter.
    
    - An analysis of the Netmon trace you've collected shows that the Time to Live (TTL) total is 64. According to the values mentioned in the [IP Time to Live (TTL) and Hop Limit Basics](https://packetpushers.net/ip-time-to-live-and-hop-limit-basics/) article, extracted in the following list, you can see that it's the Linux System that resets the package and causes the disconnection.
    
        Default TTL and Hop Limit values vary between different operating systems, as listed here:
        - Linux kernel 2.4 (circa 2001): 255 for TCP, User Datagram Protocol (UDP), and Internet Control Message Protocol (ICMP)
        - Linux kernel 4.10 (2015): 64 for TCP, UDP, and ICMP
        - Windows XP (2001): 128 for TCP, UDP, and ICMP
        - Windows 10 (2015): 128 for TCP, UDP, and ICMP
        - Windows Server 2008: 128 for TCP, UDP, and ICMP
        - Windows Server 2019 (2018): 128 for TCP, UDP, and ICMP
        - macOS (2001): 64 for TCP, UDP, and ICMP
    
        ![Screenshot showing a TTL value of 61.](<../../_media/ttl_61_16c543.png>)
        
        In the preceding example, the TTL is shown as 61 instead of 64, because when the network package reaches its destination, it needs to go through various hops, such as routers or network devices. The number of routers or network devices is deducted to produce the final TTL.
        
        In this case, you can see that a reset can be sent from the Linux System with TTL 64.
    
    -  To confirm where the reset device might come from, check the fourth hop from self-hosted IR.
     
        *Network package from Linux System A with TTL 64 -> B TTL 64 minus 1 = 63 -> C TTL 63 minus 1 = 62 -> TTL 62 minus 1 = 61 self-hosted IR*
    
    - In an ideal situation, the TTL hops number would be 128, which means that the Windows operating system is running your data factory instance. As shown in the following example, *128 minus 107 = 21 hops*, which means that 21 hops for the package were sent from the data factory instance to the self-hosted IR during the TCP 3 handshake.
     
        ![Screenshot showing a TTL value of 107.](<../../_media/ttl_107_3c8a6b.png>)
    
        Therefore, you need to engage the network team to check to see what the fourth hop is from the self-hosted IR. If it's the firewall, as with the Linux System, check any logs to see why that device resets the package after the TCP 3 handshake. 
        
        If you're unsure where to investigate, try to get the Netmon trace from both the self-hosted IR and the firewall during the problematic time. This approach will help you figure out which device might have reset the package and caused the disconnection. In this case, you also need to engage your network team to move forward.
