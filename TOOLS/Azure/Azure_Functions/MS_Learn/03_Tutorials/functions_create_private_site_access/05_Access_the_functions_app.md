---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_private_site_access/05_Access_the_functions_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Establish Azure Functions private site access - Access the functions app

[← Configure access restrictions](<04_Configure_access_restrictions.md>) · [Create a function →](<06_Create_a_function.md>) · section 5/6 of [Tutorial: Establish Azure Functions private site access](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn to set up Azure virtual network private site access for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Return to the previously created function app.  In the _Overview_ section, copy the URL.

    >[!div class="mx-imgBorder"]
    >![Get the Function app URL](<../../_media/access_function_overview_e603b1.png>)

    If you try to access the function app now from your computer outside of your virtual network, you'll receive an HTTP 403 page indicating that access is forbidden.
1. Return to the resource group and select the previously created virtual machine. In order to access the site from the VM, you need to connect to the VM via the Azure Bastion service.
1. Select **Connect** and then choose **Bastion**.
1. Provide the required username and password to log into the virtual machine. 

    > **Note**
    > For enhanced security, you should require Microsoft Entra authentication to access your virtual machines in Azure.

1. Select **Connect**. A new browser window will pop up to allow you to interact with the virtual machine.
It's possible to access the site from the web browser on the VM because the VM is accessing the site through the virtual network.  While the site is only accessible from within the designated virtual network, a public DNS entry remains.
