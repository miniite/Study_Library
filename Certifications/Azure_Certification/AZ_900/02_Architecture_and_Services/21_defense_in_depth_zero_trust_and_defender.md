---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/21_defense_in_depth_zero_trust_and_defender"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/EDE7auxyeX8?t=2320"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Defense in Depth Zero Trust and Defender for Cloud

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Azure Role-Based Access Control](<20_azure_rbac.md>) · [What Affects Azure Cost and the Marketplace →](<../03_Management_and_Governance/22_cost_factors_and_marketplace.md>)

<!-- explainer:start -->
> The seven layers of defense in depth, the three Zero Trust principles and Microsoft Defender for Cloud.
>
> From the Microsoft AZ-900 video "Azure storage and identity" ([38:40-45:30](https://youtu.be/EDE7auxyeX8?t=2320)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Defense in depth

Layered protection: if one layer is breached, the next still blocks progress.

1. **Physical** - controlled access to buildings; checkpoints and identity checks at Microsoft data centers.
2. **Identity and access** - only those who need access get it.
3. **Perimeter** - stop unauthorized access at the edge, e.g. **DDoS** protection; alerts for monitoring attacks.
4. **Network** - isolate resource access so an attack cannot spread.
5. **Compute** - secure VMs/hosts, close unneeded ports.
6. **Application** - build security into development; secure by design.
7. **Data** - control access to business/customer data and **encrypt** it.

## Zero Trust

Assume breach; verify every request as if it came from an untrusted network. Three principles:

1. **Verify explicitly** - always authenticate and authorize using all available data points.
2. **Use least-privileged access** - just-in-time and just-enough access, risk-based adaptive policies, data protection.
3. **Assume breach** - segment access by network, user, device and application; encrypt; use analytics for visibility and threat detection.

## Microsoft Defender for Cloud

Monitors **cloud, on-premises, hybrid and multi-cloud** environments; manages **security posture** and gives **threat protection**. Natively integrated with Azure, it continuously assesses newly deployed resources against best practices and gives a **prioritized list of recommendations**, aligned with the **Azure Security Benchmark** (guidelines based on widely accepted compliance frameworks).

## Check yourself

1. Name the seven defense-in-depth layers from outside in. *(physical, identity, perimeter, network, compute, application, data)*
2. Which Zero Trust principle covers just-in-time access? *(least privileged access)*
3. What does Defender for Cloud give you after scanning resources? *(prioritized recommendations)*

## Slides and screenshots (7)

**[38:46](https://youtu.be/EDE7auxyeX8?t=2326)**

![Defense in Depth Zero Trust and Defender for Cloud 38:46](<../_media/v4_065_38m46s.jpg>)

**[40:12](https://youtu.be/EDE7auxyeX8?t=2412)**

![Defense in Depth Zero Trust and Defender for Cloud 40:12](<../_media/v4_066_40m12s.jpg>)

**[40:40](https://youtu.be/EDE7auxyeX8?t=2440)**

![Defense in Depth Zero Trust and Defender for Cloud 40:40](<../_media/v4_067_40m40s.jpg>)

**[41:58](https://youtu.be/EDE7auxyeX8?t=2518)**

![Defense in Depth Zero Trust and Defender for Cloud 41:58](<../_media/v4_068_41m58s.jpg>)

**[42:18](https://youtu.be/EDE7auxyeX8?t=2538)**

![Defense in Depth Zero Trust and Defender for Cloud 42:18](<../_media/v4_069_42m18s.jpg>)

**[42:52](https://youtu.be/EDE7auxyeX8?t=2572)**

![Defense in Depth Zero Trust and Defender for Cloud 42:52](<../_media/v4_070_42m52s.jpg>)

**[43:56](https://youtu.be/EDE7auxyeX8?t=2636)**

![Defense in Depth Zero Trust and Defender for Cloud 43:56](<../_media/v4_071_43m56s.jpg>)
