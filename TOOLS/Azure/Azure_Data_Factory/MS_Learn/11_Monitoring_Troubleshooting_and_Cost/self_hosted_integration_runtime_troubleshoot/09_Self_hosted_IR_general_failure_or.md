---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/09_Self_hosted_IR_general_failure_or"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Self-hosted IR general failure or error - Can't choose the certificate because the private key is missing

[← Self-hosted IR general failure or error - Credential sync issue causes credential loss from HA](<08_Self_hosted_IR_general_failure_or.md>) · [Self-hosted IR general failure or error - Self-hosted integration runtime nodes out of the sync issue →](<10_Self_hosted_IR_general_failure_or.md>) · section 9/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Symptoms**  

    * You've imported a PFX file to the certificate store.
    * When you selected the certificate through the IR Configuration Manager UI, you received the following error message:
    
      "Failed to change intranet communication encryption mode. It is likely that certificate '\<*certificate name*>' may not have a private key that is capable of key exchange or the process may not have access rights for the private key. Please see inner exception for detail.""

- **Cause**  

    - The user account has a low privilege level and can't access the private key.
    - The certificate was generated as a signature but not as a key exchange.

- **Resolution**  

    * To operate the UI, use an account with appropriate privileges for accessing the private key.  
    * Import the certificate by running the following command:
        
        ```
        certutil -importpfx FILENAME.pfx AT_KEYEXCHANGE
        ```
