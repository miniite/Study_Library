---
id: "Certifications/Azure_Certification/AZ_900/01_Cloud_Concepts/04_service_types_and_shared_responsibility"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/01_Cloud_Concepts"
tools: ["Azure"]
source: "https://youtu.be/lVccy2Nw70M?t=1420"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# IaaS PaaS SaaS and Shared Responsibility

[↑ Cloud Concepts](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Benefits of the Cloud](<03_benefits_of_the_cloud.md>) · [Azure Account Free Tier and Portal Tour →](<../02_Architecture_and_Services/05_azure_account_free_tier_and_portal.md>)

<!-- explainer:start -->
> IaaS, PaaS and SaaS service models and how responsibility shifts between you and Microsoft (the pizza analogy).
>
> From the Microsoft AZ-900 video "Cloud fundamentals" ([23:40-31:00](https://youtu.be/lVccy2Nw70M?t=1420)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## The three service models

| Model | You get | Provider handles | You handle | Example |
|---|---|---|---|---|
| **IaaS** - Infrastructure as a Service | Rented hardware in the cloud with maximum control | Hardware, network connectivity to the internet, physical security | OS install/config/patching, network settings, databases, storage, apps | Azure Virtual Machines |
| **PaaS** - Platform as a Service | A development and deployment environment for the whole app lifecycle (develop, test, deploy, manage, update); middleware, dev tools, BI, database management | Infrastructure, OS licensing and patching | Your applications and data/access | Build a web app without managing servers |
| **SaaS** - Software as a Service | A finished application (email, finance, messaging) by subscription | Nearly everything: data center, power, network, app development, updates | Your data, the devices you allow, the users you grant access | Outlook, Salesforce, Mailchimp |

SaaS is the least flexible but the easiest to start with; IaaS is the most flexible.

## Shared responsibility model

Responsibility is a stack: physical hosts/network/data center, OS, network controls, applications, identity/directory, devices, data.

- **On-premises:** you own all of it.
- **IaaS:** Microsoft owns the physical layer; you own everything above it.
- **PaaS:** Microsoft also secures the OS and some network/app support; you still secure applications and manage who can access data.
- **SaaS:** Microsoft takes the most; you remain responsible for **data, devices and users/access**.

**Always yours, in every model: your data, the devices that connect, and the accounts/identities you grant access to.**

## Pizza analogy

- On-premises = make pizza at home from groceries (you do everything).
- PaaS = pizza delivery: you get it in a box but set the table, get drinks and clean up.
- SaaS = a pizza restaurant: table set, food and drinks ready, they clean up.

## Check yourself

1. Who patches the guest OS on an Azure VM? *(you - IaaS)*
2. Who is responsible for your data in SaaS? *(you, always)*
3. Which model gives the least control but the least effort? *(SaaS)*

## Slides and screenshots (11)

**[24:00](https://youtu.be/lVccy2Nw70M?t=1440)**

![IaaS PaaS SaaS and Shared Responsibility 24:00](<../_media/v2_034_24m00s.jpg>)

**[24:14](https://youtu.be/lVccy2Nw70M?t=1454)**

![IaaS PaaS SaaS and Shared Responsibility 24:14](<../_media/v2_035_24m14s.jpg>)

**[25:00](https://youtu.be/lVccy2Nw70M?t=1500)**

![IaaS PaaS SaaS and Shared Responsibility 25:00](<../_media/v2_036_25m00s.jpg>)

**[26:08](https://youtu.be/lVccy2Nw70M?t=1568)**

![IaaS PaaS SaaS and Shared Responsibility 26:08](<../_media/v2_037_26m08s.jpg>)

**[26:50](https://youtu.be/lVccy2Nw70M?t=1610)**

![IaaS PaaS SaaS and Shared Responsibility 26:50](<../_media/v2_038_26m50s.jpg>)

**[27:14](https://youtu.be/lVccy2Nw70M?t=1634)**

![IaaS PaaS SaaS and Shared Responsibility 27:14](<../_media/v2_039_27m14s.jpg>)

**[27:28](https://youtu.be/lVccy2Nw70M?t=1648)**

![IaaS PaaS SaaS and Shared Responsibility 27:28](<../_media/v2_040_27m28s.jpg>)

**[29:08](https://youtu.be/lVccy2Nw70M?t=1748)**

![IaaS PaaS SaaS and Shared Responsibility 29:08](<../_media/v2_041_29m08s.jpg>)

**[29:22](https://youtu.be/lVccy2Nw70M?t=1762)**

![IaaS PaaS SaaS and Shared Responsibility 29:22](<../_media/v2_042_29m22s.jpg>)

**[30:16](https://youtu.be/lVccy2Nw70M?t=1816)**

![IaaS PaaS SaaS and Shared Responsibility 30:16](<../_media/v2_043_30m16s.jpg>)

**[30:54](https://youtu.be/lVccy2Nw70M?t=1854)**

![IaaS PaaS SaaS and Shared Responsibility 30:54](<../_media/v2_044_30m54s.jpg>)
