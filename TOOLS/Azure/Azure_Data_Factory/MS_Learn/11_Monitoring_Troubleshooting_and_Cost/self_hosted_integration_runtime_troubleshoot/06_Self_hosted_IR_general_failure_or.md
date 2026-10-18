---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/06_Self_hosted_IR_general_failure_or"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Self-hosted IR general failure or error - Self-hosted integration runtime Authentication Key is missing

[← Self-hosted IR general failure or error - Self-hosted IR could not load file or assembly](<05_Self_hosted_IR_general_failure_or.md>) · [Self-hosted IR general failure or error - Can't use self-hosted IR to bridge two on-premises datastores →](<07_Self_hosted_IR_general_failure_or.md>) · section 6/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Symptoms**  

    The self-hosted integration runtime suddenly goes offline without an Authentication Key, and the Event Log displays the following error message: 
    
    "Authentication Key is not assigned yet"
    
    ![Screenshot of the integration runtime event pane showing that the Authentication Key is not yet assigned.](<../../_media/key_missing_b65f0d.png>)

- **Cause**  

    - The self-hosted IR node or logical self-hosted IR in the Azure portal was deleted.
    - A clean uninstall was performed.
    
- **Resolution**  

    If neither of the preceding causes applies, you can go to the *%programdata%\Microsoft\Data Transfer\DataManagementGateway* folder to see whether the *Configurations* file has been deleted. If it was deleted, follow the instructions in the Netwrix article [Detect who deleted a file from your Windows file servers](https://www.netwrix.com/how_to_detect_who_deleted_file.html).
    
    ![Screenshot of the event log details pane for checking the Configurations file.](<../../_media/configurations_file_a9ab1e.png>)
