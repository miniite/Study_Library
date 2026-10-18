---
id: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance/22_cost_factors_and_marketplace"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance"
tools: ["Azure"]
source: "https://youtu.be/dHdvHqKCPHw?t=180"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# What Affects Azure Cost and the Marketplace

[↑ Management and Governance](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Defense in Depth Zero Trust and Defender for Cloud](<../02_Architecture_and_Services/21_defense_in_depth_zero_trust_and_defender.md>) · [Pricing Calculator and Cost Management →](<23_pricing_calculator_and_cost_management.md>)

<!-- explainer:start -->
> The six factors that drive Azure cost, reservations, and how Azure Marketplace billing works.
>
> From the Microsoft AZ-900 video "Azure management and governance" ([03:00-08:14](https://youtu.be/dHdvHqKCPHw?t=180)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Six cost factors

1. **Resource type** - provisioning creates **metered instances**; meters track usage and produce the usage report your bill is calculated from.
2. **Consumption** - **pay-as-you-go**: bills reflect what you use in the cycle. Alternative: **reserved capacity** for a fixed amount of usage over **1 or 3 years** (databases, compute, storage), with discounts of **up to ~72%**; best for stable, predictable workloads while you can still burst on demand.
3. **Maintenance** - monitoring recommendations (e.g. shut down underused VMs) and removing resources you no longer need keep cost down.
4. **Geography** - region prices differ (electricity, labour, taxes, fees).
5. **Network traffic** - bandwidth to/from Azure data centers; **inbound data transfer is often free**, outbound is charged by **billing zone**; moving data within a region/continent is cheaper than across continents.
6. **Subscription type** - e.g. free trial: 12 months of free services, credits in the first 30 days, 25+ always-free products; some subscriptions have usage quotas.

## Azure Marketplace

Platform for **third-party** solutions: preconfigured software/servers, network firewall appliances, connectors to third-party services. You pay Azure for the Azure services plus the third party's charges (billing set by the provider). Marketplace solutions are **certified and comply with Azure policies and standards**; certification rules vary by service type.

## Check yourself

1. Which approach gives up to ~72% savings for a 1- or 3-year commitment? *(reserved capacity)*
2. Is inbound or outbound data transfer typically charged? *(outbound)*
3. Who sets billing for Marketplace third-party products? *(the provider)*

## Slides and screenshots (6)

**[03:00](https://youtu.be/dHdvHqKCPHw?t=180)**

![What Affects Azure Cost and the Marketplace 03:00](<../_media/v5_005_03m00s.jpg>)

**[03:10](https://youtu.be/dHdvHqKCPHw?t=190)**

![What Affects Azure Cost and the Marketplace 03:10](<../_media/v5_006_03m10s.jpg>)

**[04:04](https://youtu.be/dHdvHqKCPHw?t=244)**

![What Affects Azure Cost and the Marketplace 04:04](<../_media/v5_007_04m04s.jpg>)

**[04:28](https://youtu.be/dHdvHqKCPHw?t=268)**

![What Affects Azure Cost and the Marketplace 04:28](<../_media/v5_008_04m28s.jpg>)

**[05:24](https://youtu.be/dHdvHqKCPHw?t=324)**

![What Affects Azure Cost and the Marketplace 05:24](<../_media/v5_009_05m24s.jpg>)

**[07:24](https://youtu.be/dHdvHqKCPHw?t=444)**

![What Affects Azure Cost and the Marketplace 07:24](<../_media/v5_010_07m24s.jpg>)
