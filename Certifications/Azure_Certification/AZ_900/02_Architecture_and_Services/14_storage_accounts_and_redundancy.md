---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/14_storage_accounts_and_redundancy"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/EDE7auxyeX8?t=120"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Storage Accounts and Redundancy

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← VPN Gateway ExpressRoute and Azure DNS](<13_vpn_expressroute_and_dns.md>) · [Storage Services and Access Tiers →](<15_storage_services_and_access_tiers.md>)

<!-- explainer:start -->
> What a storage account is and how LRS, ZRS, GRS and GZRS keep copies of your data.
>
> From the Microsoft AZ-900 video "Azure storage and identity" ([02:00-06:10](https://youtu.be/EDE7auxyeX8?t=120)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Storage account

A storage account gives a **unique namespace** for data in Azure Storage, reachable worldwide over HTTP/HTTPS. It holds blobs, files, queues and tables; data is protected, highly available, reliable and scalable. The **account type** you choose affects the services and redundancy options available.

## Redundancy options

Multiple copies of your data protect against hardware failure, power outage and disasters.

| Option | Copies | Protects against | Notes |
|---|---|---|---|
| **LRS** - locally redundant | 3 copies in **one data center** | Hardware failure | Cheapest; no protection from a full data-center outage |
| **ZRS** - zone redundant | Copies across **multiple availability zones** in the region (synchronous) | Data-center / zone failure | |
| **GRS** - geo-redundant | LRS in primary region, then **asynchronously** copied to a secondary region hundreds of km away | Regional disaster | |
| **GZRS** - geo-zone redundant | ZRS in primary region (three zones) + LRS copy in a secondary region | Zone **and** region failure | Highest reliability; Microsoft recommends it for apps that need maximum consistency, resiliency and performance |

Think about the balance of **cost vs availability**. In the portal you can also enable **read access to the secondary region** (RA-GRS/RA-GZRS) so the paired-region copy can be read.

## Check yourself

1. Cheapest option that only protects against hardware failure? *(LRS)*
2. Which option spans zones and regions? *(GZRS)*
3. Is replication to the secondary region sync or async? *(asynchronous)*

## Slides and screenshots (5)

**[02:28](https://youtu.be/EDE7auxyeX8?t=148)**

![Storage Accounts and Redundancy 02:28](<../_media/v4_002_02m28s.jpg>)

**[02:34](https://youtu.be/EDE7auxyeX8?t=154)**

![Storage Accounts and Redundancy 02:34](<../_media/v4_003_02m34s.jpg>)

**[02:48](https://youtu.be/EDE7auxyeX8?t=168)**

![Storage Accounts and Redundancy 02:48](<../_media/v4_004_02m48s.jpg>)

**[03:24](https://youtu.be/EDE7auxyeX8?t=204)**

![Storage Accounts and Redundancy 03:24](<../_media/v4_005_03m24s.jpg>)

**[05:04](https://youtu.be/EDE7auxyeX8?t=304)**

![Storage Accounts and Redundancy 05:04](<../_media/v4_006_05m04s.jpg>)
