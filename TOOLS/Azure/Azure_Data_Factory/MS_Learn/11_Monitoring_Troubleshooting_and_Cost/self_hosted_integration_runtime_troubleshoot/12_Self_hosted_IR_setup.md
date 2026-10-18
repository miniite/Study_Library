---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/12_Self_hosted_IR_setup"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Self-hosted IR setup

[← Self-hosted IR general failure or error - UserErrorJreNotFound error message when you run a copy activity to Azure](<11_Self_hosted_IR_general_failure_or.md>) · [Self-hosted IR connectivity issues - Self-hosted integration runtime can't connect to the cloud service →](<13_Self_hosted_IR_connectivity_issues.md>) · section 12/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Integration runtime registration error

- **Symptoms**  

    You might occasionally want to run a self-hosted IR in a different account for either of the following reasons:
    - Company policy disallows the service account.
    - Some authentication is required.
    
    After you change the service account on the service pane, you might find that the integration runtime stops working, and you get the following error message:
    
    "The Integration Runtime (Self-hosted) node has encountered an error during registration. Cannot connect to the Integration Runtime (Self-hosted) Host Service."
    
    ![Screenshot of the Integration Runtime Configuration Manager window, showing an IR registration error.](<../../_media/ir_registration_error_92900f.png>)
    
- **Cause**  

    Many resources are granted only to the service account. When you change the service account to another account, the permissions of all dependent resources remain unchanged.

- **Resolution**  

    Go to the integration runtime event log to check the error.
    
    ![Screenshot of the IR event log, showing that a runtime error has occurred.](<../../_media/ir_event_log_129076.png>)
    
    * If the error in the event log is "UnauthorizedAccessException," do the following:
    
        1. Check the *DIAHostService* logon service account in the Windows service panel.
    
            ![Screenshot of the Logon service account properties pane.](<../../_media/logon_service_account_89aeeb.png>)
    
        1. Check to see whether the logon service account has read/write permissions for the *%programdata%\Microsoft\DataTransfer\DataManagementGateway* folder.
    
            - By default, if the service logon account hasn't been changed, it should have read/write permissions.
    
                ![Screenshot of the service permissions pane.](<../../_media/service_permission_2dd50e.png>)
    
            - If you've changed the service logon account, mitigate the issue by doing the following:
     
                a. Perform a clean uninstallation of the current self-hosted IR.   
                b. Install the self-hosted IR bits.  
                c. Change the service account by doing the following:  
    
                 i. Go to the self-hosted IR installation folder, and then switch to the *Microsoft Integration Runtime\4.0\Shared* folder.  
                 ii. Open a Command Prompt window by using elevated privileges. Replace *\<user>* and *\<password>* with your own username and password, and then run the following command:   
                    `dmgcmd.exe -SwitchServiceAccount "<user>" "<password>"`  
                 iii. If you want to change to the LocalSystem account, be sure to use the correct format for this account: `dmgcmd.exe -SwitchServiceAccount "NT Authority\System" ""`  
                    Do *not* use this format: `dmgcmd.exe -SwitchServiceAccount "LocalSystem" ""`     
                 iv. Optionally, because Local System has higher privileges than Administrator, you can also directly change it in "Services".  
                 v. You can use a local/domain user for the IR service logon account.            
    
                d. Register the integration runtime.
    
    * If the error is "Service 'Integration Runtime Service' (DIAHostService) failed to start. Verify that you have sufficient privileges to start system services," do the following:
    
        1. Check the *DIAHostService* logon service account in the Windows service panel.
        
            ![Screenshot of the &quot;Log On&quot; pane for the service account.](<../../_media/logon_service_account_89aeeb.png>)
    
        1. Check to see whether the logon service account has **Log on as a service** permission to start the Windows service:
    
            ![Screenshot of the &quot;Log on as service&quot; properties pane.](<../../_media/logon_as_service_171536.png>)

- **More information**  

    If neither of the preceding two resolution patterns applies in your case, try to collect the following Windows event logs: 
    - Applications and Services Logs > Integration Runtime
    - Windows Logs > Application

### Can't find the Register button to register a self-hosted IR

- **Symptoms**  

    When you register a self-hosted IR, the **Register** button isn't displayed on the Configuration Manager pane.
    
    ![Screenshot of the Configuration Manager pane, displaying a message that the integration runtime node is not registered.](<../../_media/no_register_button_3b154a.png>)

- **Cause**  

    As of the release of Integration Runtime 3.0, the **Register** button on existing integration runtime nodes has been removed to enable a cleaner and more secure environment. If a node has been registered to an integration runtime, whether it's online or not, re-register it to another integration runtime by uninstalling the previous node, and then install and register the node.
    
- **Resolution**  

    1. In Control Panel, uninstall the existing integration runtime.
    
        > **Important**
        > In the following process, select **Yes**. Do not keep data during the uninstallation process.
    
        ![Screenshot of the &quot;Yes&quot; button for deleting all user data from the integration runtime.](<../../_media/delete_data_fff58e.png>)
    
    1. If you don't have the integration runtime installer MSI file, go to [download center](https://www.microsoft.com/en-sg/download/details.aspx?id=39717) to download the latest integration runtime.
    1. Install the MSI file, and register the integration runtime.

### Unable to register the self-hosted IR because of localhost

- **Symptoms**  

    You're unable to register the self-hosted IR on a new machine when you use get_LoopbackIpOrName.
    
    **Debug:**
    A runtime error has occurred.
    The type initializer for 'Microsoft.DataTransfer.DIAgentHost.DataSourceCache' threw an exception.
    A non-recoverable error occurred during a database lookup.
     
    **Exception detail:**
    System.TypeInitializationException: The type initializer for 'Microsoft.DataTransfer.DIAgentHost.DataSourceCache' threw an exception. ---> System.Net.Sockets.SocketException: A non-recoverable error occurred during a database lookup at System.Net.Dns.GetAddrInfo(String name).

- **Cause**  

    The issue usually occurs when the localhost is being resolved.

- **Resolution**  

    Use localhost IP address 127.0.0.1 to host the file and resolve the issue.

### Self-hosted setup failed

- **Symptoms**  

    You're unable to uninstall an existing IR, install a new IR, or upgrade an existing IR to a new IR.

- **Cause**  

    The integration runtime installation depends on the Windows Installer service. You might experience installation problems for the following reasons:
    - Insufficient available disk space.
    - Lack of permissions.
    - The Windows NT service is locked.
    - CPU utilization is too high.
    - The MSI file is hosted in a slow network location.
    - Some system files or registries were touched unintentionally.

### The IR service account failed to fetch certificate access

- **Symptoms**  

    When you install a self-hosted IR via Microsoft Integration Runtime Configuration Manager, a certificate with a trusted certificate authority (CA) is generated. The certificate couldn't be applied to encrypt communication between two nodes, and the following error message is displayed: 

    "Failed to change Intranet communication encryption mode: Failed to grant Integration Runtime service account the access of to the certificate '\<*certificate name*>'. Error code 103"

- **Cause**  

    The certificate is using key storage provider (KSP) storage, which is not supported yet. To date, self-hosted IR supports only cryptographic service provider (CSP) storage.

- **Resolution**  

    We recommend that you use CSP certificates in this case.
    
    **Solution 1** 
    
    To import the certificate, run the following command:
    
    `Certutil.exe -CSP "CSP or KSP" -ImportPFX FILENAME.pfx`
    
    ![Screenshot of the certutil command for importing the certificate.](<../../_media/use_certutil_74f007.png>)
    
    **Solution 2** 
    
    To convert the certificate, run the following commands:
    
    `openssl pkcs12 -in .\xxxx.pfx -out .\xxxx_new.pem -password pass: <EnterPassword>`
    `openssl pkcs12 -export -in .\xxxx_new.pem -out xxxx_new.pfx`
    
    Before and after conversion:
    
    ![Screenshot of the result before the certificate conversion.](<../../_media/before_certificate_change_bd1556.png>)
    
    ![Screenshot of the result after the certificate conversion.](<../../_media/after_certificate_change_fb464c.png>)
    
### Self-hosted integration runtime version 5.x

For the upgrade to version 5.x of the self-hosted integration runtime, we require **.NET Framework Runtime 4.7.2** or later. On the download page, you'll find download links for the latest 4.x version and the latest two 5.x versions. 

For Azure Data Factory v2 and Azure Synapse customers:
- If automatic update is on and you've already upgraded your .NET Framework Runtime to 4.7.2 or later, the self-hosted integration runtime will be automatically upgraded to the latest 5.x version.
- If automatic update is on and you haven't upgraded your .NET Framework Runtime to 4.7.2 or later, the self-hosted integration runtime won't be automatically upgraded to the latest 5.x version. The self-hosted integration runtime will stay in the current 4.x version. You can see a warning for a .NET Framework Runtime upgrade in the portal and the self-hosted integration runtime client.
- If automatic update is off and you've already upgraded your .NET Framework Runtime to 4.7.2 or later, you can manually download the latest 5.x and install it on your machine.
- If automatic update is off and you haven't upgraded your .NET Framework Runtime to 4.7.2 or later. When you try to manually install self-hosted integration runtime 5.x and register the key, you will be required to upgrade your .NET Framework Runtime version first.
