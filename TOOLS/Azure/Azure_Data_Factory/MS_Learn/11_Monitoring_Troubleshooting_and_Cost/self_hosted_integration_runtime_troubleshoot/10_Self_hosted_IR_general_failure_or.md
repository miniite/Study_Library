---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/10_Self_hosted_IR_general_failure_or"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Self-hosted IR general failure or error - Self-hosted integration runtime nodes out of the sync issue

[← Self-hosted IR general failure or error - Can't choose the certificate because the private key is missing](<09_Self_hosted_IR_general_failure_or.md>) · [Self-hosted IR general failure or error - UserErrorJreNotFound error message when you run a copy activity to Azure →](<11_Self_hosted_IR_general_failure_or.md>) · section 10/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Symptoms**  

    Self-hosted integration runtime nodes try to sync the credentials across nodes but get stuck in the process and encounter the error message below after a while:
    
    "The Integration Runtime (Self-hosted) node is trying to sync the credentials across nodes. It may take several minutes."
    
    >**Note**
    >If this error appears for over 10 minutes, check the connectivity with the dispatcher node.
    
- **Cause**  

    The reason is that the worker nodes do not have access to the private keys. This can be confirmed from the self-hosted integration runtime logs below:
    
    `[14]0460.3404::05/07/21-00:23:32.2107988 [System] A fatal error occurred when attempting to access the TLS server credential private key. The error code returned from the cryptographic module is 0x8009030D. The internal error state is 10001.`
    
    You have no issue with the sync process when you use the service principal authentication in the linked service. However, when you switch the authentication type to account key, the syncing issue started. This is because the self-hosted integration runtime service runs under a service account (NT SERVICE\DIAHostService) and it need to be added to the private key permissions.
 
- **Resolution**  

    To solve this issue, you need to add the self-hosted integration runtime service account (NT SERVICE\DIAHostService) to the private key permissions. You can apply the following steps:
    
    1. Open your Microsoft Management Console (MMC) Run Command.
    
        ![Screenshot that shows the MMC Run Command](<../../_media/management_console_run_command_d62d36.png>)
    
    1. In the MMC pane, apply the following steps:
    
        ![Screenshot that shows the second step to add self-hosted IR service account to the private key permissions.](<../../_media/add_service_account_to_private_key_1_130b25.png>)
    
        1. Select **File**.
        1. Choose **Add/Remove Snap-in** in the drop-down menu.
        1. Select **Certificates** in the "Available snap-ins" pane.
        1. Select **Add**.
        1. In the pop-up "Certificates snap-in" pane, choose **Computer account**.
        1. Select **Next**.
        1. In the "Select Computer" pane, choose **Local computer: the computer this console is running on**.
        1. Select **Finish**.
        1. Select **OK** in the "Add or Remove Snap-ins" pane.
    
    1. In the pane of MMC, move on with the following steps:
    
        ![Screenshot that shows the third step to add self-hosted IR service account to the private key permissions.](<../../_media/add_service_account_to_private_key_2_d80606.png>)
    
        1. From the left folder list, select **Console Root -> Certificates (Local Computer) -> Personal -> Certificates**.
        1. Right-click the **Microsoft Intune Beta MDM**.
        1. Select **All Tasks** in the drop-down list.
        1. Select **Manage Private Keys**.
        1. Select **Add** under "Group or user names".
        1. Select **NT SERVICE\DIAHostService** to grant it full control access to this certificate, apply and save. 
        1. Select **Check Names** and then select **OK**.
        1. In the "Permissions" pane, select **Apply** and then select **OK**.
