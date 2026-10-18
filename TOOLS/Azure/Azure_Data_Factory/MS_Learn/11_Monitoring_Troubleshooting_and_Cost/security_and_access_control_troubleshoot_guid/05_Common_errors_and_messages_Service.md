---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/security_and_access_control_troubleshoot_guid/05_Common_errors_and_messages_Service"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse Analytics security and access control issues - Common errors and messages - Service private DNS zone overrides Azure Resource Manager DNS resolution causing 'Not found' error

[← Common errors and messages - Unable to register IR authentication key on Self-hosted VMs due to private link](<04_Common_errors_and_messages_Unable.md>) · [Common errors and messages - Connection error in public endpoint →](<06_Common_errors_and_messages_Connect.md>) · section 5/8 of [Troubleshoot Azure Data Factory and Synapse Analytics security and access control issues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to troubleshoot security and access control issues in Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### Cause
Both Azure Resource Manager and the service are using the same private zone creating a potential conflict on customer's private DNS with a scenario where the Azure Resource Manager records won't be found.

#### Resolution
1. Find Private DNS zones **privatelink.azure.com** in Azure portal.
![Screenshot of finding Private DNS zones.](<../../_media/private_dns_zones_aea3ea.png>)
2. Check if there's an A record **adf**.
![Screenshot of A record.](<../../_media/a_record_caa9a5.png>)
3.    Go to **Virtual network links**, delete all records.
![Screenshot of virtual network link.](<../../_media/virtual_network_link_364686.png>)
4.    Navigate to your service in Azure portal and recreate the private endpoint for the portal.
![Screenshot of recreating private endpoint.](<../../_media/create_private_endpoint_b9df32.png>)
5.    Go back to Private DNS zones, and check if there's a new private DNS zone **privatelink.adf.azure.com**.
![Screenshot of new DNS record.](<../../_media/check_dns_record_dafddf.png>)
