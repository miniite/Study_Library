---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/13_vpn_expressroute_and_dns"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/OWmC6K1O6lo?t=3390"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# VPN Gateway ExpressRoute and Azure DNS

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Virtual Networks Peering and Network Security Groups](<12_virtual_networks_peering_and_nsg.md>) · [Storage Accounts and Redundancy →](<14_storage_accounts_and_redundancy.md>)

<!-- explainer:start -->
> Connecting on-premises to Azure with VPN Gateway versus ExpressRoute, and Azure DNS name resolution.
>
> From the Microsoft AZ-900 video "Azure architecture and networking" ([56:30-63:45](https://youtu.be/OWmC6K1O6lo?t=3390)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## VPN and VPN Gateway

A **virtual private network (VPN)** is an encrypted "tunnel" across the public internet, like tinted glass on a glass house. It links private networks over the public internet and masks addresses. An Azure **VPN gateway** securely moves data between Azure VNets and on-premises machines and between VNets. Each network can have one gateway entry point that connects to many places.

## ExpressRoute

A **private connection** between Microsoft data centers and your on-premises infrastructure that **does not use the public internet**. More secure, more reliable, faster with predictable latency; can lower data-transfer cost. Connects to Azure and Microsoft 365. **Global Reach** links your on-premises sites to each other through ExpressRoute circuits (e.g. an Asia office and a European data center).

| | VPN Gateway | ExpressRoute |
|---|---|---|
| Path | Encrypted over the **public internet** | **Dedicated private** connection |
| Performance/security | Good | Higher, predictable |

## Azure DNS

DNS is the internet's phone book (names to IP addresses). **Azure DNS** hosts DNS domains (**zones** of records) on Azure infrastructure, managed with Azure tools, APIs and credentials, billed by usage. Records can update automatically when resources move. A global network of DNS servers answers each query from the **nearest** server for resilience and speed.

## Check yourself

1. Which option avoids the public internet? *(ExpressRoute)*
2. What is a DNS zone? *(a collection of DNS records for a domain)*
3. What does ExpressRoute Global Reach do? *(connects on-premises sites to each other over ExpressRoute)*

## Slides and screenshots (8)

**[56:30](https://youtu.be/OWmC6K1O6lo?t=3390)**

![VPN Gateway ExpressRoute and Azure DNS 56:30](<../_media/v3_115_56m30s.jpg>)

**[57:04](https://youtu.be/OWmC6K1O6lo?t=3424)**

![VPN Gateway ExpressRoute and Azure DNS 57:04](<../_media/v3_116_57m04s.jpg>)

**[58:52](https://youtu.be/OWmC6K1O6lo?t=3532)**

![VPN Gateway ExpressRoute and Azure DNS 58:52](<../_media/v3_117_58m52s.jpg>)

**[59:24](https://youtu.be/OWmC6K1O6lo?t=3564)**

![VPN Gateway ExpressRoute and Azure DNS 59:24](<../_media/v3_118_59m24s.jpg>)

**[59:36](https://youtu.be/OWmC6K1O6lo?t=3576)**

![VPN Gateway ExpressRoute and Azure DNS 59:36](<../_media/v3_119_59m36s.jpg>)

**[61:46](https://youtu.be/OWmC6K1O6lo?t=3706)**

![VPN Gateway ExpressRoute and Azure DNS 61:46](<../_media/v3_120_61m46s.jpg>)

**[61:50](https://youtu.be/OWmC6K1O6lo?t=3710)**

![VPN Gateway ExpressRoute and Azure DNS 61:50](<../_media/v3_121_61m50s.jpg>)

**[63:26](https://youtu.be/OWmC6K1O6lo?t=3806)**

![VPN Gateway ExpressRoute and Azure DNS 63:26](<../_media/v3_122_63m26s.jpg>)
