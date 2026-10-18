---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_on_premise_s/06_Creating_Forwarding_Rule_to_Endpoi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint - Creating Forwarding Rule to Endpoint

[← Create backend servers](<05_Create_backend_servers.md>) · [Create a Private Endpoint to Private Link Service →](<07_Create_a_Private_Endpoint_to_Priva.md>) · section 6/8 of [Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - This tutorial provides steps for using the Azure portal to set up Private Link Service and access on-premises SQL Server from Managed Virtual Network (VNet) using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Log in and copy script [ip_fwd.sh](https://github.com/sajitsasi/az-ip-fwd/blob/main/ip_fwd.sh) to your backend server VMs. 

2. Run the script with the following options:
   
    ```bash
    sudo bash ./ip_fwd.sh -i eth0 -f 1433 -a <FQDN/IP> -b 1433
    ```
   Set the placeholder `<FQDN/IP>` is your target SQL Server IP.
    
    > **Note**
    > FQDN doesn't work for on-premises SQL Server unless you add a record in Azure DNS zone.
    
4. Run the following command and check the iptables in your backend server VMs. You can see one record in your iptables with your target IP.<br/>

   ```bash
   sudo iptables -t nat -v -L PREROUTING -n --line-number
   ```

   ![Screenshot that shows the command record.](<../../_media/command_record_1_956b64.png>)

    > **Note**
    > If you have more than one SQL Server or data sources, you need to define multiple load balancer rules and IP table records with different ports. Otherwise, there will be some conflict. For example,<br/>
    >
    > |                  |Port in load balancer rule|Backend port in load balance rule|Command run in backend server VM|
    > |------------------|---------|--------|---------|
    > |**SQL Server 1**|1433 |1433 |sudo bash ./ip_fwd.sh -i eth0 -f 1433 -a <FQDN/IP> -b 1433|
    > |**SQL Server 2**|1434 |1434 |sudo bash ./ip_fwd.sh -i eth0 -f 1434 -a <FQDN/IP> -b 1433|

    > **Important**
    > The configuration within the virtual machine (VM) isn't permanent. This means that each time the VM restarts, it requires reconfiguration.
