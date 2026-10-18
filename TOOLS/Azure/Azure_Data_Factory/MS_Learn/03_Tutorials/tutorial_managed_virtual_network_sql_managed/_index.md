---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_sql_managed"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access SQL Managed Instance from Data Factory Managed VNET using Private Endpoint

**Learn page, split into 7 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance)

<!-- explainer:start -->
> **From Microsoft Learn** - This tutorial provides steps for using the Azure portal to setup Private Link Service and access SQL Managed Instance from Managed VNET using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-sql-managed-instance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> SQL Managed Instance now has native support for private endpoints. Instead of implementing the solution in this document, we recommend creating a private endpoint directly to the SQL Managed Instance resource as described in [Managed private endpoints](<../../12_Security/managed_virtual_network_private_endpoint/02_Managed_private_endpoints.md#managed-private-endpoints>).

This tutorial provides steps for using the Azure portal to setup Private Link Service and 
access SQL Managed Instance from Managed VNET using Private Endpoint.

![Screenshot that shows the access model of SQL MI.](<../../_media/sql_mi_access_model_a3eb05.png>)

> **Note**
> When using this solution to connect to Azure SQL Database Managed Instance, **"Redirect"** connection policy is not supported, you need to switch to **"Proxy"** mode.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create a standard load balancer](<02_Create_a_standard_load_balancer.md>)
3. [Create load balancer resources](<03_Create_load_balancer_resources.md>)
4. [Create a private link service](<04_Create_a_private_link_service.md>)
5. [Create backend servers](<05_Create_backend_servers.md>)
6. [Creating Forwarding Rule to Endpoint](<06_Creating_Forwarding_Rule_to_Endpoi.md>)
7. [Create a linked service and test the connection](<07_Create_a_linked_service_and_test_t.md>)
