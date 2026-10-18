---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/17_Self_hosted_IR_connectivity_issues"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Self-hosted IR connectivity issues - Couldn't establish a trust relationship for the SSL/TLS secure channel

[← Self-hosted IR connectivity issues - Analyze the Netmon trace](<16_Self_hosted_IR_connectivity_issues.md>) · [Related content →](<18_Related_content.md>) · section 17/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Symptoms**  

    The self-hosted IR couldn't connect to the Azure Data Factory or Azure Synapse service.
    
    When you check the self-hosted IR event log after going to **Windows** > **Event viewer (logs)** > **Applications and Services Logs** > **Integration Runtime**, you'll find the following error message.
    
    "The underlying connection was closed: Could not establish trust relationship for the SSL/TLS secure channel. The remote certificate is invalid according to the validation procedure."
    
    The simplest way to check the server certificate of the service is to open the service URL in your browser. For example, open the check server certificate link (```https://eu.frontend.clouddatahub.net/```) on the machine where the self-hosted IR is installed, and then view the server certificate information.
    
    ![Screenshot of the check server certificate pane of the Azure Data Factory service.](<../../_media/server_certificate_612578.png>)
    
    ![Screenshot of the window for checking the server certification path.](<../../_media/certificate_path_03f466.png>)

- **Cause**  

    There are two possible reasons for this issue:
    
    - Reason 1: The root CA of the service's server certificate isn't trusted on the machine where the self-hosted IR is installed. 
    - Reason 2: You're using a proxy in your environment, the server certificate of the service is replaced by the proxy, and the replaced server certificate isn't trusted by the machine where the self-hosted IR is installed.

- **Resolution**  

    - For reason 1: Make sure that the service's server certificate and its certificate chain are trusted by the machine where the self-hosted IR is installed.
    - For reason 2: Either trust the replaced root CA on the self-hosted IR machine, or configure the proxy not to replace the service's server certificate.
    
    For more information about trusting certificates on Windows, see [Installing the trusted root certificate](https://learn.microsoft.com/en-us/skype-sdk/sdn/articles/installing-the-trusted-root-certificate).
    
- **Additional information**  
    We've rolled out a new SSL certificate, which is signed from DigiCert. Check to see whether the DigiCert Global Root G2 is in the trusted root CA.
    
    ![Screenshot showing the DigiCert Global Root G2 folder in the Trusted Root Certification Authorities directory.](<../../_media/trusted_root_ca_check_7faced.png>)
    
    If it isn't in the trusted root CA, [download it here](http://cacerts.digicert.com/DigiCertGlobalRootG2.crt).
