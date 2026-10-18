---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/security_and_access_control_troubleshoot_guid/08_Sharing_Self_hosted_Integration_Ru"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Synapse Analytics security and access control issues - Sharing Self-hosted Integration Runtime

[← Common errors and messages - Internal error while trying to Delete a data factory or Synapse workspace with Customer Managed Key (CMK) and User Assigned Managed Identity (UA-MI)](<07_Common_errors_and_messages_Interna.md>) · [overview ↑](<_index.md>) · section 8/8 of [Troubleshoot Azure Data Factory and Synapse Analytics security and access control issues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to troubleshoot security and access control issues in Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/security-and-access-control-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Sharing a self-hosted IR from a different tenant isn't supported 

#### Symptoms

You might notice other data factories (on different tenants) as you're attempting to share the self-hosted IR from the UI, but you can't share it across data factories that are on different tenants.

#### Cause

The self-hosted IR can't be shared across tenants.

## Related content

For more help with troubleshooting, try the following resources:

*  [Private Link for Data Factory](<../../12_Security/data_factory_private_link/_index.md>)
*  [Data Factory blog](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/bg-p/AzureDataFactoryBlog)
*  [Data Factory feature requests](https://learn.microsoft.com/en-us/answers/topics/azure-data-factory.html)
- [Azure videos](https://learn.microsoft.com/en-us/shows/data-exposed/?products=azure&terms=data-factory)
*  [Microsoft Q&A page](https://learn.microsoft.com/en-us/answers/topics/azure-data-factory.html)
*  [Stack overflow forum for Data Factory](https://stackoverflow.com/questions/tagged/azure-data-factory)
*  [X information about Data Factory](https://x.com/hashtag/DataFactory)
