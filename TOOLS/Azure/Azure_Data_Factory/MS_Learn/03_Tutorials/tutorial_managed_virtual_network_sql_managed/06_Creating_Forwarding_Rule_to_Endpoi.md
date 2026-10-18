---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_sql_managed/06_Creating_Forwarding_Rule_to_Endpoi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access SQL Managed Instance from Data Factory Managed VNET using Private Endpoint - Creating Forwarding Rule to Endpoint

[← Create backend servers](<05_Create_backend_servers.md>) · [Create a linked service and test the connection →](<07_Create_a_linked_service_and_test_t.md>) · section 6/7 of [Tutorial: How to access SQL Managed Instance from Data Factory Managed VNET using Private Endpoint](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - This tutorial provides steps for using the Azure portal to setup Private Link Service and access SQL Managed Instance from Managed VNET using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Login and copy script [ip_fwd.sh](https://github.com/sajitsasi/az-ip-fwd/blob/main/ip_fwd.sh) to your backend server VMs.

   > **Note**
   > This script will only temporarily set IP forwarding. To make this setting permanent, please ensure that the line "net.ipv4.ip_forward=1" is uncommented in the file /etc/sysctl.conf

1. Run the script on with the following options:<br/>
    **sudo ./ip_fwd.sh -i eth0 -f 1433 -a <FQDN/IP> -b 1433**<br/>
    <FQDN/IP> is the host of your SQL Managed Instance.

3. Run below command and check the iptables in your backend server VMs. You can see one record in   your iptables with your target IP. <br/>
    **sudo iptables -t nat -v -L PREROUTING -n --line-number**
    
    ![Screenshot that shows the command record.](<../../_media/command_record_2_b6046a.png>)

    >[!Note]
    > Note: If you have more than one SQL MI or other data sources, you need to define multiple load balancer rules and IP table records with different ports. Otherwise, there will be some conflict. For example,<br/>
    >
    >|                  |Port in load balancer rule|Backend port in load balance rule|Command run in backend server VM|
    >|------------------|---------|--------|---------|
    >|**SQL MI 1**|1433 |1433 |sudo ./ip_fwd.sh -i eth0 -f 1433 -a <FQDN/IP> -b 1433|
    >|**SQL MI 2**|1434 |1434 |sudo ./ip_fwd.sh -i eth0 -f 1434 -a <FQDN/IP> -b 1433|
    
    >[!Note]
    > Run the script again every time you restart the VMs behind the load balancer.

## Create a Private Endpoint to Private Link Service

1. Select All services in the left-hand menu, select All resources, and then select your 
data factory from the resources list.
2. Select **Author & Monitor** to launch the Data Factory UI in a separate tab.
3. Go to the **Manage** tab and then go to the **Managed private endpoints** section.
4. Select + **New** under **Managed private endpoints**.
5. Select the **Private Link Service** tile from the list and select **Continue**.
6. Enter the name of private endpoint and select **myPrivateLinkService** in private 
link service list.
7. Add FQDN of your target SQL Managed Instance.

   ![Screenshot that shows the private endpoint settings.](<../../_media/private_endpoint_5_eb6d57.png>)

8. Create private endpoint.
