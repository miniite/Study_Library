---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_private_site_access"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Establish Azure Functions private site access

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to set up Azure virtual network private site access for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial shows you how to enable [private site access](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>) with Azure Functions. By using private site access, you can require that your function code is only triggered from a specific virtual network.

Private site access is useful in scenarios when access to the function app needs to be limited to a specific virtual network. For example, the function app may be applicable to only employees of a specific organization, or services which are within the specified virtual network (such as another Azure Function, Azure Virtual Machine, or an AKS cluster).

If a Functions app needs to access Azure resources within the virtual network, or connected via [service endpoints](https://learn.microsoft.com/en-us/azure/azure-functions/../virtual-network/virtual-network-service-endpoints-overview), then [virtual network integration](<../functions_create_vnet/_index.md>) is needed.

In this tutorial, you learn how to configure private site access for your function app:

> [!div class="checklist"]
> * Create a virtual machine
> * Create an Azure Bastion service
> * Create an Azure Functions app
> * Configure a virtual network service endpoint
> * Create and deploy an Azure Function
> * Invoke the function from outside and within the virtual network

If you don’t have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.

## Sections (read in order)

1. [Topology + Create a virtual machine](<01_Topology_Create_a_virtual_machine.md>)
2. [Configure Azure Bastion](<02_Configure_Azure_Bastion.md>)
3. [Create an Azure Functions app](<03_Create_an_Azure_Functions_app.md>)
4. [Configure access restrictions](<04_Configure_access_restrictions.md>)
5. [Access the functions app](<05_Access_the_functions_app.md>)
6. [Create a function](<06_Create_a_function.md>)
