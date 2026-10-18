---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/06_regions_zones_and_pairs"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/OWmC6K1O6lo?t=614"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Regions Availability Zones and Region Pairs

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Azure Account Free Tier and Portal Tour](<05_azure_account_free_tier_and_portal.md>) · [Resources Resource Groups Subscriptions and Management Groups →](<07_resources_groups_subscriptions_management_groups.md>)

<!-- explainer:start -->
> Azure regions, availability zones, region pairs and sovereign regions, plus the datacenters.microsoft.com map demo.
>
> From the Microsoft AZ-900 video "Azure architecture and networking" ([10:14-19:00](https://youtu.be/OWmC6K1O6lo?t=614)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Regions

A **region** is a geographical area with at least one data center (often several nearby, interconnected by low-latency networking). Azure allocates and load-balances resources within it. When you deploy a resource you usually pick a region; some services or VM sizes exist only in certain regions, and you should choose a region close to your users. Azure has **60+ regions** across **140 countries**.

**Global services** need no region choice: Microsoft Entra ID, Azure Traffic Manager, Azure DNS.

## Availability zones

**Availability zones** are physically separate data centers **within one region**, each with independent power, cooling and networking - an isolation boundary. If one zone fails, the others continue. Zones are linked by private high-speed fibre. A region that supports zones has **at least three**. Not every service supports zones (some only for certain tiers, regions or SKUs).

## Region pairs

Most regions are paired with another region in the same geography, **at least 300 miles (482 km)** apart, so one disaster, outage or power/network failure is unlikely to hit both. Services can fail over to the paired region. Examples on the slide: West US - East US, Southeast Asia - East Asia.

## Sovereign regions

Isolated Azure environments for specific governments/jurisdictions:

- **Azure Government (US)** - physically and logically isolated for US agencies and partners; operated by screened US citizens, extra compliance checks; same underlying technology (IaaS, PaaS, SaaS).
- **Azure China** - isolated environment inside China, operated by **21Vianet** (Microsoft does not directly run the data centers).

## Demo: datacenters.microsoft.com

Public 3D globe/map/table of regions. Click a region for location, opening year and compliance info; filter by compliance, disaster recovery, sustainability features and availability zones; see "coming soon" regions; take the data-center tour.

## Check yourself

1. Minimum number of zones in a zone-enabled region? *(three)*
2. Minimum distance between paired regions? *(300 miles / 482 km)*
3. Who operates Azure China? *(21Vianet)*
4. Name two global services. *(Entra ID, Traffic Manager, Azure DNS)*

## Slides and screenshots (9)

**[10:20](https://youtu.be/OWmC6K1O6lo?t=620)**

![Regions Availability Zones and Region Pairs 10:20](<../_media/v3_028_10m20s.jpg>)

**[10:44](https://youtu.be/OWmC6K1O6lo?t=644)**

![Regions Availability Zones and Region Pairs 10:44](<../_media/v3_029_10m44s.jpg>)

**[11:26](https://youtu.be/OWmC6K1O6lo?t=686)**

![Regions Availability Zones and Region Pairs 11:26](<../_media/v3_030_11m26s.jpg>)

**[11:44](https://youtu.be/OWmC6K1O6lo?t=704)**

![Regions Availability Zones and Region Pairs 11:44](<../_media/v3_031_11m44s.jpg>)

**[12:48](https://youtu.be/OWmC6K1O6lo?t=768)**

![Regions Availability Zones and Region Pairs 12:48](<../_media/v3_032_12m48s.jpg>)

**[14:04](https://youtu.be/OWmC6K1O6lo?t=844)**

![Regions Availability Zones and Region Pairs 14:04](<../_media/v3_033_14m04s.jpg>)

**[15:18](https://youtu.be/OWmC6K1O6lo?t=918)**

![Regions Availability Zones and Region Pairs 15:18](<../_media/v3_034_15m18s.jpg>)

**[15:38](https://youtu.be/OWmC6K1O6lo?t=938)**

![Regions Availability Zones and Region Pairs 15:38](<../_media/v3_035_15m38s.jpg>)

**[18:24](https://youtu.be/OWmC6K1O6lo?t=1104)**

![Regions Availability Zones and Region Pairs 18:24](<../_media/v3_036_18m24s.jpg>)
