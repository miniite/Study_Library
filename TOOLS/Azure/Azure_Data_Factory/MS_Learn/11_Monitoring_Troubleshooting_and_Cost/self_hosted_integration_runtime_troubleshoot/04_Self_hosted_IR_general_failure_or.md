---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/self_hosted_integration_runtime_troubleshoot/04_Self_hosted_IR_general_failure_or"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot self-hosted integration runtime - Self-hosted IR general failure or error - Self-hosted IR high availability (HA) SSL certificate issue

[← Self-hosted IR general failure or error - Concurrent jobs limit issue](<03_Self_hosted_IR_general_failure_or.md>) · [Self-hosted IR general failure or error - Self-hosted IR could not load file or assembly →](<05_Self_hosted_IR_general_failure_or.md>) · section 4/18 of [Troubleshoot self-hosted integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/18)** - Learn how to troubleshoot self-hosted integration runtime issues in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/self-hosted-integration-runtime-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Symptoms**  

    The self-hosted IR work node has reported the following error:
    
    "Failed to pull shared states from primary node net.tcp://abc.cloud.corp.Microsoft.com:8060/ExternalService.svc/. Activity ID: XXXXX The X.509 certificate CN=abc.cloud.corp.Microsoft.com, OU=test, O=Microsoft chain building failed. The certificate that was used has a trust chain that cannot be verified. Replace the certificate or change the certificateValidationMode. The revocation function was unable to check revocation because the revocation server was offline."

- **Cause**  

    When you handle cases that are related to an SSL/TLS handshake, you might encounter some issues related to certificate chain verification. 

- **Resolution**  

    - Here's a quick, intuitive way to troubleshoot an X.509 certificate chain build failure:
     
        1. Export the certificate, which needs to be verified. To do so, do the following:
        
           a. In Windows, select **Start**, start typing **certificates**, and then select **Manage computer certificates**.
           
           b. In File Explorer, on the left pane, search for the certificate that you want to check, right-click it, and then select **All tasks** > **Export**.
        
            ![Screenshot of the &quot;All Tasks&quot; > &quot;Export&quot; control for a certificate on the &quot;Manage computer certificates&quot; pane.](<../../_media/export_tasks_f1e9ec.png>)
    
        2. Copy the exported certificate to the client machine. 
        3. On the client side, in a Command Prompt window, run the following command. Be sure to replace *\<certificate path>* and *\<output txt file path>* with the actual paths.
        
            ```
            Certutil -verify -urlfetch    <certificate path>   >     <output txt file path> 
            ```
    
            For example:
    
            ```
            Certutil -verify -urlfetch c:\users\test\desktop\servercert02.cer > c:\users\test\desktop\Certinfo.txt
            ```
        4. Check for errors in the output TXT file. You can find the error summary at the end of the TXT file.
    
            For example: 
    
            ![Screenshot of an error summary at the end of the TXT file.](<../../_media/error_summary_358811.png>)
    
            If you don't see an error at the end of the log file, as shown in the following screenshot, you can consider that the certificate chain has been built successfully on the client machine.
            
            ![Screenshot of a log file showing no errors.](<../../_media/log_file_3bce14.png>)      
    
    - If an AIA (Authority Information Access), CDP (CRL Distribution Point), or OCSP (Online Certificate Status Protocol) file name extension is configured in the certificate file, you can check it in a more intuitive way:
     
        1. Get this information by checking the certificate details, as shown in the following screenshot:
        
            ![Screenshot of certificate details.](<../../_media/certificate_detail_436c39.png>)
        
        1. Run the following command. Be sure to replace *\<certificate path>* with the actual path of the certificate.
        
            ```
              Certutil   -URL    <certificate path> 
            ```
        
            The URL Retrieval tool opens. 
            
        1. To verify certificates with AIA, CDP, and OCSP file name extensions, select **Retrieve**.
    
            ![Screenshot of the URL Retrieval Tool and the Retrieve button.](<../../_media/retrieval_button_05450d.png>)
     
            You've built the certificate chain successfully if the certificate status from AIA is *Verified* and the certificate status from CDP or OCSP is *Verified*.
    
            If you fail when you try to retrieve AIA or CDP, work with your network team to get the client machine ready to connect to the target URL. It will be enough if either the HTTP path or the Lightweight Directory Access Protocol (LDAP) path can be verified.
