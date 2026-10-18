---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_on_premise_s"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint

**Learn page, split into 8 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - This tutorial provides steps for using the Azure portal to set up Private Link Service and access on-premises SQL Server from Managed Virtual Network (VNet) using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial provides steps for using the Azure portal to set up Private Link Service and access on-premises SQL Server from a managed virtual network using a private endpoint. Using a managed virtual network ensures that traffic to and from your on-premises SQL source will all pass through your own private endpoint, thereby securing exposure to the public cloud with an extra layer of security and isolation. The required resources mentioned below are necessary to support the scenario.

> **Note**
> The solution presented in this article describes SQL Server connectivity, but you can use a similar approach to connect and query other available [on-premises connectors](<../../05_Connectors_and_Data_Movement/connector_overview/_index.md>) that are supported in Azure Data Factory.

![Screenshot that shows the access model of SQL server.](<../../_media/sql_server_access_model_a26f74.png>)

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create a standard load balancer](<02_Create_a_standard_load_balancer.md>)
3. [Create load balancer resources](<03_Create_load_balancer_resources.md>)
4. [Create a private link service](<04_Create_a_private_link_service.md>)
5. [Create backend servers](<05_Create_backend_servers.md>)
6. [Creating Forwarding Rule to Endpoint](<06_Creating_Forwarding_Rule_to_Endpoi.md>)
7. [Create a Private Endpoint to Private Link Service](<07_Create_a_Private_Endpoint_to_Priva.md>)
8. [Create a linked service and test the connection](<08_Create_a_linked_service_and_test_t.md>)
