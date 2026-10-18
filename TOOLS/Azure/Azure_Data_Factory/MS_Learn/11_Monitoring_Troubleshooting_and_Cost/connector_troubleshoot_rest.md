---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/connector_troubleshoot_rest"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-rest"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot the REST connector in Azure Data Factory and Azure Synapse

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-rest)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to troubleshoot issues with the REST connector in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-rest](https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-rest); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article provides suggestions to troubleshoot common problems with the REST connector in Azure Data Factory and Azure Synapse.

## Error code: RestSinkCallFailed

- **Message**: `Rest Endpoint responded with Failure from server. Check the error from server:%message;`

- **Cause**: This error occurs when a data factory or Synapse pipeline talks to the REST endpoint over HTTP protocol, and the request operation fails.

- **Recommendation**: Check the HTTP status code or the message in the error message and fix the remote server issue.

## Error code: RestSourceCallFailed

- **Message**: `The HttpStatusCode %statusCode; indicates failure.&#xA;Request URL: %requestUri;&#xA;Response payload:%payload;`

- **Cause**: This error occurs when Azure Data Factory talks to the REST endpoint over HTTP protocol, and the request operation fails.

- **Recommendation**: Check the HTTP status code or the request URL or the response payload in the error message and fix the remote server issue.

## Error code: RestSinkUNSupportedCompressionType

- **Message**: `User Configured CompressionType is Not Supported By Azure Data Factory：%message;`

- **Recommendation**: Check the supported compression types for the REST sink.

## Unexpected network response from the REST connector

- **Symptoms**: The endpoint sometimes receives an unexpected response (400, 401, 403, 500) from the REST connector.

- **Cause**: The REST source connector uses the URL and HTTP method/header/body from the linked service/dataset/copy source as parameters when it constructs an HTTP request. The issue is most likely caused by some mistakes in one or more specified parameters.

- **Resolution**: 
    - Use 'curl' in a Command Prompt window to see whether the parameter is the cause (**Accept** and **User-Agent** headers should always be included):
    
      `curl -i -X <HTTP method> -H <HTTP header1> -H <HTTP header2> -H "Accept: application/json" -H "User-Agent: azure-data-factory/2.0" -d '<HTTP body>' <URL>`
      
      If the command returns the same unexpected response, fix the preceding parameters with 'curl' until it returns the expected response. 

      You can also use 'curl--help' for more advanced usage of the command.

    - If only the REST connector returns an unexpected response, contact Microsoft support for further troubleshooting.
    
    - Note that 'curl' might not be suitable to reproduce an SSL certificate validation issue. In some scenarios, the 'curl' command was executed successfully without encountering any SSL certificate validation issues. But when the same URL is executed in a browser, no SSL certificate is actually returned for the client to establish trust with server.

      Tools like **Fiddler** are recommended for the preceding case.

## The service principal certificate in Azure Key Vault isn't correct

- **Message**: `"Failed to create certificate from certificate raw data and password. Cannot find the requested object."` 
- **Cause**: Only support the base64 string service principal certificate for Rest connector service principal certificate authentication.
- **Recommendation**: Follow this [section](<../05_Connectors_and_Data_Movement/connector_rest/04_Linked_service_properties.md#save-the-service-principal-certificate-in-azure-key-vault>) to save the service principal certificate in Azure Key Vault correctly.

## Related content

For more troubleshooting help, try these resources:

- [Connector troubleshooting guide](<connector_troubleshoot_guide/_index.md>)
- [Data Factory blog](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/bg-p/AzureDataFactoryBlog)
- [Data Factory feature requests](https://learn.microsoft.com/en-us/answers/topics/azure-data-factory.html)
- [Azure videos](https://learn.microsoft.com/en-us/shows/data-exposed/?products=azure&terms=data-factory)
- [Microsoft Q&A page](https://learn.microsoft.com/en-us/answers/topics/azure-data-factory.html)
- [Stack Overflow forum for Data Factory](https://stackoverflow.com/questions/tagged/azure-data-factory)
- [X information about Data Factory](https://x.com/hashtag/DataFactory)
