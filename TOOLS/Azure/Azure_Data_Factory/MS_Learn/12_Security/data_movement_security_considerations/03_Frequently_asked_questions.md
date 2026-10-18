---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/data_movement_security_considerations/03_Frequently_asked_questions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-movement-security-considerations"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Security considerations for data movement in Azure Data Factory - Frequently asked questions

[← Hybrid scenarios](<02_Hybrid_scenarios.md>) · [overview ↑](<_index.md>) · section 3/3 of [Security considerations for data movement in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Describes basic security infrastructure that data movement services in Azure Data Factory use to help secure your data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-movement-security-considerations](https://learn.microsoft.com/en-us/azure/data-factory/data-movement-security-considerations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Can the self-hosted integration runtime be shared across different data factories?**

Yes. More details [here](https://azure.microsoft.com/blog/sharing-a-self-hosted-integration-runtime-infrastructure-with-multiple-data-factories/).

**What are the port requirements for the self-hosted integration runtime to work?**

The self-hosted integration runtime makes HTTP-based connections to access the internet. The outbound ports 443 must be opened for the self-hosted integration runtime to make this connection. Open inbound port 8060 only at the machine level (not the corporate firewall level) for credential manager application. If Azure SQL Database or Azure Synapse Analytics is used as the source or the destination, you need to open port 1433 as well. For more information, see the [Firewall configurations and allow list setting up for IP addresses](#firewall-configurations-and-allow-list-setting-up-for-ip-addresses) section.

## Related content

For information about Azure Data Factory Copy Activity performance, see [Copy Activity performance and tuning guide](<../../05_Connectors_and_Data_Movement/copy_activity_performance/_index.md>).
