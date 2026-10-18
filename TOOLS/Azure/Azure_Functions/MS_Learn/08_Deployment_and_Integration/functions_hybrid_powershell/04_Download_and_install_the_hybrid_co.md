---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_hybrid_powershell/04_Download_and_install_the_hybrid_co"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hybrid-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managing hybrid environments with PowerShell in Azure Functions and App Service Hybrid Connections - Download and install the hybrid connection

[← Create a hybrid connection for the function app](<03_Create_a_hybrid_connection_for_the.md>) · [Test the function →](<05_Test_the_function.md>) · section 4/6 of [Managing hybrid environments with PowerShell in Azure Functions and App Service Hybrid Connections](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to configure Hybrid Connections in Azure Relay to connect a PowerShell function app to on-premises resources, which can then be used to remotely manage the on-premises resource.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hybrid-powershell](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hybrid-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Select **Download connection manager** to save the *.msi* file locally on your computer.

    ![Download the installer.](<../../_media/download_hybrid_connection_installer_2c3c1b.png>)

1. Copy the *.msi* file from your local computer to the on-premises server.
1. Run the Hybrid Connection Manager installer to install the service on the on-premises server.

    ![Install the hybrid connection.](<../../_media/hybrid_installation_a6f055.png>)

1. From the portal, open the hybrid connection and then copy the gateway connection string to the clipboard.

    ![Copy the hybrid connection string.](<../../_media/copy_hybrid_connection_ad447e.png>)

1. Open the Hybrid Connection Manager UI on the on-premises server.

    ![Open the Hybrid Connection UI.](<../../_media/hybrid_connection_ui_466530.png>)

1. Select **Enter Manually** and paste the connection string from the clipboard.

    ![Paste the hybrid connection.](<../../_media/enter_manual_connection_d593af.png>)

1. Restart the Hybrid Connection Manager from PowerShell if it doesn't show as connected.
    ```powershell
    Restart-Service HybridConnectionManager
    ```

## Create an app setting for the password of an administrator account

1. Under **Settings** for your function app, select **Configuration**. 
1. Select **+ New application setting**.

    ![Configure a password for the administrator account.](<../../_media/select_configuration_2e42e9.png>)

1. Name the setting **ContosoUserPassword**, and enter the password. Select **OK**.
1. Select **Save** to store the password in the function application.

## Create a function HTTP trigger

1. In your function app, select **Functions**, and then select **+ Add**.

    ![Create new HTTP trigger.](<../../_media/create_http_trigger_function_1eb9d5.png>)

1. Select the **HTTP trigger** template, name the new function, and select **Create Function**.

    ![Name and create the new HTTP trigger function.](<../../_media/create_new_http_function_60fc14.png>)
