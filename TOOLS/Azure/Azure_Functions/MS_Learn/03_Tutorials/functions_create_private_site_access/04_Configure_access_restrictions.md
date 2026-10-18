---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_private_site_access/04_Configure_access_restrictions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Establish Azure Functions private site access - Configure access restrictions

[← Create an Azure Functions app](<03_Create_an_Azure_Functions_app.md>) · [Access the functions app →](<05_Access_the_functions_app.md>) · section 4/6 of [Tutorial: Establish Azure Functions private site access](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn to set up Azure virtual network private site access for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The next step is to configure [access restrictions](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-ip-restrictions) to ensure only resources on the virtual network can invoke the function.

[Private site](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>) access is enabled by creating an Azure Virtual Network [service endpoint](https://learn.microsoft.com/en-us/azure/azure-functions/../virtual-network/virtual-network-service-endpoints-overview) between the function app and the specified virtual network. Access restrictions are implemented via service endpoints. Service endpoints ensure only traffic originating from within the specified virtual network can access the designated resource. In this case, the designated resource is the Azure Function.

1. Within the function app, select the **Networking** link under the _Settings_ section header.
1. The _Networking_ page is the starting point to configure Azure Front Door, the Azure CDN, and also Access Restrictions.
1. Select **Configure Access Restrictions** to configure private site access.
1. On the _Access Restrictions_ page, you see only the default restriction in place. The default doesn't place any restrictions on access to the function app.  Select **Add rule** to create a private site access restriction configuration.
1. In the _Add Access Restriction_ pane, provide a _Name_, _Priority_, and _Description_ for the new rule.
1. Select **Virtual Network** from the _Type_ drop-down box, then select the previously created virtual network, and then select the **Tutorial** subnet. 
    > **Note**
    > It may take several minutes to enable the service endpoint.
1. The _Access Restrictions_ page now shows that there is a new restriction. It may take a few seconds for the _Endpoint status_ to change from Disabled through Provisioning to Enabled.

    >**Important**
    > Each function app has an [Advanced Tool (Kudu) site](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-ip-restrictions#restrict-access-to-an-scm-site) that is used to manage function app deployments. This site is accessed from a URL like: `<FUNCTION_APP_NAME>.scm.azurewebsites.net`. Enabling access restrictions on the Kudu site prevents the deployment of the project code from a local developer workstation, and then an agent is needed within the virtual network to perform the deployment.
