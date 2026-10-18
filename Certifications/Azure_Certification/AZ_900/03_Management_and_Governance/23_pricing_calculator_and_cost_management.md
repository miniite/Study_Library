---
id: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance/23_pricing_calculator_and_cost_management"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance"
tools: ["Azure"]
source: "https://youtu.be/dHdvHqKCPHw?t=494"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Pricing Calculator and Cost Management

[↑ Management and Governance](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← What Affects Azure Cost and the Marketplace](<22_cost_factors_and_marketplace.md>) · [Tags for Organizing Resources →](<24_tags_for_organizing_resources.md>)

<!-- explainer:start -->
> Estimating Azure cost with the Pricing Calculator (demo) and tracking real spend with Cost Management and cost analysis.
>
> From the Microsoft AZ-900 video "Azure management and governance" ([08:14-15:30](https://youtu.be/dHdvHqKCPHw?t=494)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Pricing Calculator

Free public web tool that **estimates** hourly/monthly cost of provisioning Azure resources (compute, storage, networking). Estimates only - not the exact bill. Log in to save estimates.

Demo observations:
- Products on the left, **example scenarios**, and a **saved estimates** tab.
- **VM:** region, OS (Windows costs more than Linux), tier, size, number of instances, hours; **1-year / 3-year reservations** give about 24% / 45% off in the demo; **Azure Hybrid Benefit** (bring your own licences) also saves.
- **Storage account:** region, performance, access tier, redundancy - LRS about $19/month vs **GZRS about $68/month** in the example; add operations and data transfer.
- **Export** to Excel (currency selectable) for a total.

## Cost Management

Tracks spending of Azure resources, sets **budgets** and **cost alerts**, can automate tasks; found in the billing/resource management area or as a standalone tool across scopes; works in the Azure portal, Microsoft 365 admin center or Power BI; sends emails and alerts.

**Cost analysis** gives a visual overview: costs by billing cycle, region, resource; accumulated cost over time reveals trends and drivers and the impact on budgets.

## Check yourself

1. Is the Pricing Calculator exact? *(no, an estimate)*
2. Which Azure tool sets budgets and cost alerts? *(Cost Management)*
3. Name two ways to cut VM cost in the demo. *(reservations, Hybrid Benefit, Linux)*

## Slides and screenshots (16)

**[08:28](https://youtu.be/dHdvHqKCPHw?t=508)**

![Pricing Calculator and Cost Management 08:28](<../_media/v5_011_08m28s.jpg>)

**[09:36](https://youtu.be/dHdvHqKCPHw?t=576)**

![Pricing Calculator and Cost Management 09:36](<../_media/v5_012_09m36s.jpg>)

**[10:08](https://youtu.be/dHdvHqKCPHw?t=608)**

![Pricing Calculator and Cost Management 10:08](<../_media/v5_013_10m08s.jpg>)

**[10:14](https://youtu.be/dHdvHqKCPHw?t=614)**

![Pricing Calculator and Cost Management 10:14](<../_media/v5_014_10m14s.jpg>)

**[10:24](https://youtu.be/dHdvHqKCPHw?t=624)**

![Pricing Calculator and Cost Management 10:24](<../_media/v5_015_10m24s.jpg>)

**[10:38](https://youtu.be/dHdvHqKCPHw?t=638)**

![Pricing Calculator and Cost Management 10:38](<../_media/v5_016_10m38s.jpg>)

**[11:12](https://youtu.be/dHdvHqKCPHw?t=672)**

![Pricing Calculator and Cost Management 11:12](<../_media/v5_017_11m12s.jpg>)

**[11:28](https://youtu.be/dHdvHqKCPHw?t=688)**

![Pricing Calculator and Cost Management 11:28](<../_media/v5_018_11m28s.jpg>)

**[12:10](https://youtu.be/dHdvHqKCPHw?t=730)**

![Pricing Calculator and Cost Management 12:10](<../_media/v5_019_12m10s.jpg>)

**[12:44](https://youtu.be/dHdvHqKCPHw?t=764)**

![Pricing Calculator and Cost Management 12:44](<../_media/v5_020_12m44s.jpg>)

**[13:00](https://youtu.be/dHdvHqKCPHw?t=780)**

![Pricing Calculator and Cost Management 13:00](<../_media/v5_021_13m00s.jpg>)

**[13:08](https://youtu.be/dHdvHqKCPHw?t=788)**

![Pricing Calculator and Cost Management 13:08](<../_media/v5_022_13m08s.jpg>)

**[13:30](https://youtu.be/dHdvHqKCPHw?t=810)**

![Pricing Calculator and Cost Management 13:30](<../_media/v5_023_13m30s.jpg>)

**[13:46](https://youtu.be/dHdvHqKCPHw?t=826)**

![Pricing Calculator and Cost Management 13:46](<../_media/v5_024_13m46s.jpg>)

**[14:16](https://youtu.be/dHdvHqKCPHw?t=856)**

![Pricing Calculator and Cost Management 14:16](<../_media/v5_025_14m16s.jpg>)

**[14:44](https://youtu.be/dHdvHqKCPHw?t=884)**

![Pricing Calculator and Cost Management 14:44](<../_media/v5_026_14m44s.jpg>)
