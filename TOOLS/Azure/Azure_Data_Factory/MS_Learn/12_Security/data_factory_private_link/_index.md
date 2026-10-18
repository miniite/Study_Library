---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/data_factory_private_link"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Private Link for Azure Data Factory

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how Azure Private Link works in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

By using Azure Private Link, you can connect to various platform as a service (PaaS) deployments in Azure via a private endpoint. A private endpoint is a private IP address within a specific virtual network and subnet. For a list of PaaS deployments that support Private Link functionality, see [Private Link documentation](https://learn.microsoft.com/en-us/azure/data-factory/../private-link/index.yml).

## Sections (read in order)

1. [Secure communication between customer networks and Data Factory](<01_Secure_communication_between_custo.md>)
2. [Configure private endpoint for communication between self-hosted IR and Data Factory](<02_Configure_private_endpoint_for_com.md>)
3. [DNS changes for private endpoints](<03_DNS_changes_for_private_endpoints.md>)
4. [Set up a private endpoint link for Data Factory](<04_Set_up_a_private_endpoint_link_for.md>)
