---
id: "TOOLS/Databricks/MS_Learn/18_Compute/real_time_pricing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time-pricing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Real-Time pricing

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time-pricing)

<!-- explainer:start -->
> **From Microsoft Learn** - Review pricing for Lakehouse Real-Time (Lakehouse//RT) during the Beta, including per-region SKU prices and the introductory discount.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time-pricing](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time-pricing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page describes pricing for [Lakehouse Real-Time](<real_time/_index.md>) (Lakehouse//RT) during the Beta. Pricing information will be added to the [Azure Databricks pricing page](https://azure.microsoft.com/pricing/details/databricks/) at a later date.

Azure Databricks might update this pricing when the product becomes generally available, or before.

Note

Lakehouse//RT is being offered with a 30% introductory discount through a lower DBU emission rate until January 31, 2027.

## Azure Databricks pricing

Important

- **Until October 10, 2026**: Lakehouse//RT is billed at the same rates as Serverless SQL. See [Serverless SQL pricing](https://azure.microsoft.com/pricing/details/databricks/).
- **Starting October 10, 2026**: Lakehouse//RT will be billed on the Lakehouse Serverless Compute SKU at the regional rates shown in the table below.

The following table shows the Lakehouse//RT pricing by region that takes effect on October 10, 2026:

| Region | Region code | Premium tier (per DBU) |
| --- | --- | --- |
| Australia Central | `australiacentral` | $0.88 |
| Australia Central 2 | `australiacentral2` | $0.88 |
| Australia East | `australiaeast` | $0.88 |
| Australia Southeast | `australiasoutheast` | $0.91 |
| Brazil South | `brazilsouth` | $1.11 |
| Canada Central | `canadacentral` | $0.78 |
| Canada East | `canadaeast` | $0.78 |
| Central India | `centralindia` | $0.74 |
| Central US | `centralus` | $0.79 |
| East Asia | `eastasia` | $0.96 |
| East US | `eastus` | $0.70 |
| East US 2 | `eastus2` | $0.70 |
| France Central | `francecentral` | $0.82 |
| Germany West Central | `germanywestcentral` | $0.83 |
| Japan East | `japaneast` | $0.90 |
| Japan West | `japanwest` | $0.90 |
| Korea Central | `koreacentral` | $0.91 |
| Malaysia West | `malaysiawest` | $0.78 |
| Mexico Central | `mexicocentral` | $0.77 |
| North Central US | `northcentralus` | $0.70 |
| North Europe | `northeurope` | $0.78 |
| Norway East | `norwayeast` | $1.00 |
| Qatar Central | `qatarcentral` | $0.86 |
| South Africa North | `southafricanorth` | $0.98 |
| South Central US | `southcentralus` | $0.84 |
| South India | `southindia` | $0.99 |
| Southeast Asia | `southeastasia` | $0.88 |
| Sweden Central | `swedencentral` | $0.74 |
| Switzerland North | `switzerlandnorth` | $1.09 |
| Switzerland West | `switzerlandwest` | $1.42 |
| UAE North | `uaenorth` | $0.85 |
| UK South | `uksouth` | $0.81 |
| UK West | `ukwest` | $0.85 |
| West Central US | `westcentralus` | $0.84 |
| West Europe | `westeurope` | $0.83 |
| West India | `westindia` | $0.90 |
| West US | `westus` | $0.82 |
| West US 2 | `westus2` | $0.70 |
| West US 3 | `westus3` | $0.70 |

Displayed pricing does not guarantee product availability in that region. For product availability, see [Serverless availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure).

## Promotional pricing

Azure Databricks is offering a 30% introductory discount until January 31, 2027. The discount comes from a lower Databricks Unit (DBU) emission rate: your workloads consume 30% fewer DBUs, while SKU prices stay the same during the promotional period. For example, if your workloads consumed 10 DBUs for an hour, you would be billed for 7 DBUs (30% discount) at the prices stated above.
