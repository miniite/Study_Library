---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/connector_troubleshoot_ftp_sftp_http/01_FTP"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-ftp-sftp-http"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot the FTP, SFTP, and HTTP connectors in Azure Data Factory and Azure Synapse - FTP

[← overview](<_index.md>) · [SFTP →](<02_SFTP.md>) · section 1/3 of [Troubleshoot the FTP, SFTP, and HTTP connectors in Azure Data Factory and Azure Synapse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to troubleshoot issues with the FTP, SFTP, and HTTP connectors in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-ftp-sftp-http](https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-ftp-sftp-http); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Error code: FtpFailedToConnectToFtpServer

- **Message**: `Failed to connect to FTP server. Please make sure the provided server information is correct, and try again.`

- **Cause**: An incorrect linked service type might be used for the FTP server, such as using the Secure FTP (SFTP) linked service to connect to an FTP server.

- **Recommendation**:  Check the port of the target server. FTP uses port 21.

### Error code: FtpFailedToReadFtpData

- **Message**: `Failed to read data from ftp: The remote server returned an error: 227 Entering Passive Mode (*,*,*,*,*,*).`

- **Cause**: Port range between 1024 to 65535 isn't open for data transfer under passive mode supported by the data factory or Synapse pipeline.

- **Recommendation**:  Check the firewall settings of the target server. Open port 1024-65535 or port range specified in FTP server to SHIR/Azure IR IP address.
