---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/connector_troubleshoot_ftp_sftp_http/03_HTTP"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-ftp-sftp-http"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot the FTP, SFTP, and HTTP connectors in Azure Data Factory and Azure Synapse - HTTP

[← SFTP](<02_SFTP.md>) · [overview ↑](<_index.md>) · section 3/3 of [Troubleshoot the FTP, SFTP, and HTTP connectors in Azure Data Factory and Azure Synapse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to troubleshoot issues with the FTP, SFTP, and HTTP connectors in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-ftp-sftp-http](https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-ftp-sftp-http); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Error code: HttpFileFailedToRead

- **Message**: `Failed to read data from http server. Check the error from http server：%message;`

- **Cause**: This error occurs when a data factory or a Synapse pipeline talks to the HTTP server, but the HTTP request operation fails.

- **Recommendation**:  Check the HTTP status code in the error message, and fix the remote server issue.

### Error code: HttpSourceUnsupportedStatusCode

- **Message**: `Http source doesn't support HTTP Status Code '%code;'.`

- **Cause**: This error happens when Azure Data Factory requests HTTP source but gets unexpected status code.

- **Recommendation**: For more information about HTTP status code, see this [document](https://learn.microsoft.com/en-us/troubleshoot/developer/webapps/iis/www-administration-management/http-status-code).

## Related content

For more troubleshooting help, try these resources:

- [Connector troubleshooting guide](<../connector_troubleshoot_guide/_index.md>)
- [Data Factory blog](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/bg-p/AzureDataFactoryBlog)
- [Data Factory feature requests](https://learn.microsoft.com/en-us/answers/topics/azure-data-factory.html)
- [Azure videos](https://learn.microsoft.com/en-us/shows/data-exposed/?products=azure&terms=data-factory)
- [Microsoft Q&A page](https://learn.microsoft.com/en-us/answers/topics/azure-data-factory.html)
- [Stack Overflow forum for Data Factory](https://stackoverflow.com/questions/tagged/azure-data-factory)
- [X information about Data Factory](https://x.com/hashtag/DataFactory)
