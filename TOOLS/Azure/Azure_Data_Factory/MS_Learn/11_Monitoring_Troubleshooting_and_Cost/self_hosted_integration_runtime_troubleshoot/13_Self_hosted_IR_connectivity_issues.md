---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/13_Self_hosted_IR_connectivity_issues"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Self-hosted IR connectivity issues - Self-hosted integration runtime can't connect to the cloud service

[← Self-hosted IR setup](<12_Self_hosted_IR_setup.md>) · [Self-hosted IR connectivity issues - Error message: Self-hosted integration runtime node/logical self-hosted IR is in Inactive/ "Running (Limited)" state →](<14_Self_hosted_IR_connectivity_issues.md>) · section 13/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Symptoms**  

    When you attempt to register the self-hosted integration runtime, Configuration Manager displays the following error message:
    
    "The Integration Runtime (Self-hosted) node has encountered an error during registration."
    
    ![Screenshot of the &quot;The Integration Runtime (Self-hosted) node has encountered an error during registration&quot; message.](<../../_media/unable_to_connect_to_cloud_service_7664de.png>)
    
- **Cause**  

    The self-hosted IR can't connect to the service back end. This issue is usually caused by network settings in the firewall.

- **Resolution**  

    1. Check to see whether the integration runtime service is running. If it is, go to step 2.
        
       ![Screenshot showing that the self-hosted IR service is running.](<../../_media/integration_runtime_service_running_stat_710abe.png>)
        
    1. If no proxy is configured on the self-hosted IR, which is the default setting, run the following PowerShell command on the machine where the self-hosted integration runtime is installed:
    
        ```powershell
        (New-Object System.Net.WebClient).DownloadString("https://wu2.frontend.clouddatahub.net/")
        ```      
    
       > **Note**
       > The service URL might vary, depending on the location of your data factory or Synapse workspace instance. To find the service URL, use the Manage page of the UI in your data factory or Azure Synapse instance to find **Integration runtimes** and select your self-hosted IR to edit it.  There select the **Nodes** tab and select **View Service URLs**.
                
        The following is the expected response:
                
        ![Screenshot of the PowerShell command response.](<../../_media/powershell_command_response_25c78e.png>)
            
    1. If you don't receive the response you had expected, use one of the following methods, as appropriate:
                
        * If you receive a "Remote name could not be resolved" message, there's a Domain Name System (DNS) issue. Contact your network team to fix the issue.
        * If you receive an "ssl/tls cert is not trusted" message, check the certificate (```https://wu2.frontend.clouddatahub.net/```) to see whether it's trusted on the machine, and then install the public certificate by using Certificate Manager. This action should mitigate the issue.
        * Go to **Windows** > **Event viewer (logs)** > **Applications and Services Logs** > **Integration Runtime**, and check for any failure that's caused by DNS, a firewall rule, or company network settings. If you find such a failure, forcibly close the connection. Because every company has its own customized network settings, contact your network team to troubleshoot these issues.
    
    1. If "proxy" has been configured on the self-hosted integration runtime, verify that your proxy server can access the service endpoint. For a sample command, see [PowerShell, web requests, and proxies](https://stackoverflow.com/questions/571429/powershell-web-requests-and-proxies).    
                    
        ```powershell
        $user = $env:username
        $webproxy = (get-itemproperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet
        Settings').ProxyServer
        $pwd = Read-Host "Password?" -assecurestring
        $proxy = new-object System.Net.WebProxy
        $proxy.Address = $webproxy
        $account = new-object System.Net.NetworkCredential($user,[Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($pwd)), "")
        $proxy.credentials = $account
        $url = "https://wu2.frontend.clouddatahub.net/"
        $wc = new-object system.net.WebClient
        $wc.proxy = $proxy
        $webpage = $wc.DownloadData($url)
        $string = [System.Text.Encoding]::ASCII.GetString($webpage)
        $string
        ```
    
    The following is the expected response:
                
    ![Screenshot of the expected PowerShell command response.](<../../_media/powershell_command_response_25c78e.png>)
    
    > **Note**
    > Proxy considerations:
    > * Check to see whether the proxy server needs to be put on the Safe Recipients list. If so, make sure [these domains](<../../12_Security/data_movement_security_considerations/02_Hybrid_scenarios.md#firewall-requirements-for-on-premisesprivate-network>) are on the Safe Recipients list.
    > * Check to see whether SSL/TLS certificate `wu2.frontend.clouddatahub.net/` is trusted on the proxy server.
    > * If you're using Active Directory authentication on the proxy, change the service account to the user account that can access the proxy as "Integration Runtime Service."
