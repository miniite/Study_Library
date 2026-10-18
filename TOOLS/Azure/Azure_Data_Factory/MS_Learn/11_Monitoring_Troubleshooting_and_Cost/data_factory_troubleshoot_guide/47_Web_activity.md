---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_troubleshoot_guide/47_Web_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse pipelines - Web activity

[← HDInsight - HDI activity stuck in preparing for cluster](<46_HDInsight_HDI_activity_stuck_in_pr.md>) · [General →](<48_General.md>) · section 47/48 of [Troubleshoot Azure Data Factory and Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 47/48)** - Learn how to troubleshoot external control activities in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Error code: 2001

- **Message**: `The length of execution output is over limit (around 4MB currently).`

- **Cause**: The execution output is greater than 4 MB in size but the maximum supported output response payload size is 4 MB.

- **Recommendation**: Make sure the execution output size does not exceed 4 MB. For more information, see [How to scale out the size of data moving using Azure Data Factory](https://learn.microsoft.com/en-us/answers/questions/700102/how-to-scale-out-the-size-of-data-moving-using-azu.html).

### Error code: 2002

- **Message**: `The payload including configurations on activity/dataSet/linked service is too large. Please check if you have settings with very large value and try to reduce its size.`

- **Cause**: The payload you are attempting to send is too large.

- **Recommendation**: Refer to [Payload is too large](<48_General.md#payload-is-too-large>).

### Error code: 2003

- **Message**: `There are substantial concurrent external activity executions which is causing failures due to throttling under subscription <subscription id>, region <region code> and limitation <current limit>. Please reduce the concurrent executions. For limits, refer https://aka.ms/adflimits.`

- **Cause**: Too many activities are running concurrently. This can happen when too many pipelines are triggered at once.

- **Recommendation**: Reduce pipeline concurrency. You might have to distribute the trigger time of your pipelines.  

### Error code: 2010

- **Message**: `The Self-hosted Integration Runtime ‘<SHIR name>’ is offline`

- **Cause**: The self-hosted integration runtime is offline or the Azure integration runtime is expired or not registered.

- **Recommendation**: Make sure your self-hosted integration runtime is up and running. Refer to [Troubleshoot self-hosted integration runtime](<../self_hosted_integration_runtime_troubleshoot/_index.md>) for more information.

### Error code: 2105

- **Message**: `The value type '<provided data type>', in key '<key name>' is not expected type '<expected data type>'`

- **Cause**: Data generated in the dynamic content expression doesn't match with the key and causes JSON parsing failure.

- **Recommendation**: Look at the key field and fix the dynamic content definition.

### Error code: 2108

- **Message**: `Error calling the endpoint '<URL>'. Response status code: 'NA - Unknown'. More details: Exception message: 'NA - Unknown [ClientSideException] Invalid Url: <URL>. Please verify Url or integration runtime is valid and retry. Localhost URLs are allowed only with SelfHosted Integration Runtime'`

- **Cause**: Unable to reach the URL provided. This can occur because there was a network connection issue, the URL was unresolvable, or a localhost URL was being used on an Azure integration runtime.

- **Recommendation**: Verify that the provided URL is accessible.

<br /> 

- **Message**: `Error calling the endpoint '%url;'. Response status code: '%code;'`

- **Cause**: The request failed due to an underlying issue such as network connectivity, a DNS failure, a server certificate validation, or a timeout.

- **Recommendation**: Use Fiddler/Netmon/Wireshark to validate the request.

    **Using Fiddler**
    
    To use **Fiddler** to create an HTTP session of the monitored web application:
    
    1. Download, install, and open [Fiddler](https://www.telerik.com/download/fiddler).
    
    1. If your web application uses HTTPS, go to **Tools** > **Fiddler Options** > **HTTPS**.
    
       1. In the HTTPS tab, select both **Capture HTTPS CONNECTs** and **Decrypt HTTPS traffic**.
    
          ![Screenshot of Fiddler options.](<../../_media/fiddler_options_4e6a25.png>)
    
    1. If your application uses TLS/SSL certificates, add the Fiddler certificate to your device.
    
       Go to: **Tools** > **Fiddler Options** > **HTTPS** > **Actions** > **Export Root Certificate to Desktop**.
    
    1. Turn off capturing by going to **File** > **Capture Traffic**. Or press **F12**.
    
    1. Clear your browser's cache so that all cached items are removed and must be downloaded again.
    
    1. Create a request:
    
    1. Select the **Composer** tab.
    
       1. Set the HTTP method and URL.
     
       1. If needed, add headers and a request body.
    
       1. Select **Execute**.
    
    1. Turn on traffic capturing again, and complete the problematic transaction on your page.
    
    1. Go to: **File** > **Save** > **All Sessions**.
    
    For more information, see [Getting started with Fiddler](https://docs.telerik.com/fiddler/Configure-Fiddler/Tasks/ConfigureFiddler).

### Error code: 2113

- **Message**: `ExtractAuthorizationCertificate: Unable to generate a certificate from a Base64 string/password combination`

- **Cause**: Unable to generate certificate from Base64 string/password combination.

- **Recommendation**: Verify that the Base64 encoded PFX certificate and password combination you are using are correctly entered.

### Error code: 2403

- **Message**: `Get access token from MSI failed for Datafactory <DF name>, region <region code>. Please verify resource url is valid and retry.`

- **Cause**: Unable to acquire an access token from the resource URL provided.

- **Recommendation**: Verify that you have provided the correct resource URL for your managed identity.
