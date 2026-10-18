---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/managed_virtual_network_private_endpoint/03_Interactive_authoring"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Factory managed virtual network - Interactive authoring

[← Managed private endpoints](<02_Managed_private_endpoints.md>) · [Time to live →](<04_Time_to_live.md>) · section 3/7 of [Azure Data Factory managed virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn about managed virtual network and managed private endpoints in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint](https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Interactive authoring capabilities support functionalities like test connection, browse folder list and table list, get schema, and preview data. You can enable interactive authoring when you create or edit an Azure integration runtime in an Azure Data Factory managed virtual network. The backend service preallocates compute for interactive authoring functionalities. Otherwise, the compute is allocated every time you perform an interactive operation, which takes more time. The time to live (TTL) for interactive authoring is 60 minutes by default, which means it automatically becomes disabled 60 minutes after the last interactive authoring operation. You can change the TTL value according to your needs.

![Screenshot that shows interactive authoring.](<../../_media/interactive_authoring_f4efb8.png>)
