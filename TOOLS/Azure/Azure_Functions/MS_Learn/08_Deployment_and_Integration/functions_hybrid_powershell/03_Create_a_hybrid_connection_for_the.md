---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_hybrid_powershell/03_Create_a_hybrid_connection_for_the"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hybrid-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managing hybrid environments with PowerShell in Azure Functions and App Service Hybrid Connections - Create a hybrid connection for the function app

[← Create a PowerShell function app in the portal](<02_Create_a_PowerShell_function_app_i.md>) · [Download and install the hybrid connection →](<04_Download_and_install_the_hybrid_co.md>) · section 3/6 of [Managing hybrid environments with PowerShell in Azure Functions and App Service Hybrid Connections](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to configure Hybrid Connections in Azure Relay to connect a PowerShell function app to on-premises resources, which can then be used to remotely manage the on-premises resource.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hybrid-powershell](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hybrid-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Hybrid connections are configured from the networking section of the function app:

1. Under **Settings** in the function app you just created, select **Networking**. 
1. Select **Configure your hybrid connections endpoints**.
   
    ![Configure the hybrid connection endpoints.](<../../_media/configure_hybrid_connection_endpoint_2c8fa1.png>)

1. Select **Add hybrid connection**.
   
    ![Add a hybrid connection.](<../../_media/hybrid_connection_overview_85ae46.png>)

1. Enter information about the hybrid connection as shown after the following screenshot. For **Endpoint Host**, use the host name of the on-premises server for which you created the self-signed certificate. You'll have connection issues when the certificate name and the host name of the on-premise server don't match. The port matches the default Windows remote management service port that was defined on the server earlier.
  
      ![Add hybrid connection.](<../../_media/add_hybrid_connection_775a4d.png>)

    | Setting      | Suggested value  |
    | ------------ | ---------------- |
    | **Hybrid connection name** | ContosoHybridOnPremisesServer |
    | **Endpoint Host** | finance1 |
    | **Endpoint Port** | 5986 |
    | **Servicebus namespace** | Create New |
    | **Location** | Pick an available location |
    | **Name** | contosopowershellhybrid | 

1. Select **OK** to create the hybrid connection.
