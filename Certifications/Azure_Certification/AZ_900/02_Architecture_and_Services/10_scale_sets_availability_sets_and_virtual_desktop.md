---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/10_scale_sets_availability_sets_and_virtual_desktop"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/OWmC6K1O6lo?t=2290"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Scale Sets Availability Sets and Azure Virtual Desktop

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Virtual Machines and the Cloud Shell Demo](<09_virtual_machines_and_cloud_shell_demo.md>) · [Containers Functions and App Service →](<11_containers_functions_and_app_service.md>)

<!-- explainer:start -->
> VM scale sets, availability sets (update and fault domains) and Azure Virtual Desktop.
>
> From the Microsoft AZ-900 video "Azure architecture and networking" ([38:10-42:20](https://youtu.be/OWmC6K1O6lo?t=2290)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Virtual machine scale sets

Groups of **identical VMs** with built-in **load balancing** and management. A load balancer spreads requests across instances; during maintenance of one instance, traffic shifts to others. Scale sets **add or remove instances automatically** as demand changes.

Benefits: easy to create/manage many VMs, higher availability and resilience, adapts to changing demand, large scale (**up to 1,000 instances** in the video).

## Availability sets

Protect against a network or power failure taking down all VMs by spreading them across:

- **Update domains** - groups of VMs restarted together during planned maintenance, so only some groups restart at once.
- **Fault domains** - groups sharing power and network hardware. By default a set uses **three fault domains**.

No extra cost: you pay only for the VMs.

## Azure Virtual Desktop

A cloud virtualization service for desktops and apps: a cloud-hosted Windows desktop from any location and device (most modern browsers). Centralized management of desktop security, **MFA** for sign-in, **role-based access control**, data and apps isolated from local hardware, single- or multi-session isolation.

## Check yourself

1. Scale set vs availability set - which adds/removes VMs automatically? *(scale set)*
2. Default number of fault domains? *(three)*
3. What does an update domain control? *(which VMs reboot together during maintenance)*

## Slides and screenshots (6)

**[38:16](https://youtu.be/OWmC6K1O6lo?t=2296)**

![Scale Sets Availability Sets and Azure Virtual Desktop 38:16](<../_media/v3_084_38m16s.jpg>)

**[38:50](https://youtu.be/OWmC6K1O6lo?t=2330)**

![Scale Sets Availability Sets and Azure Virtual Desktop 38:50](<../_media/v3_085_38m50s.jpg>)

**[40:02](https://youtu.be/OWmC6K1O6lo?t=2402)**

![Scale Sets Availability Sets and Azure Virtual Desktop 40:02](<../_media/v3_086_40m02s.jpg>)

**[40:26](https://youtu.be/OWmC6K1O6lo?t=2426)**

![Scale Sets Availability Sets and Azure Virtual Desktop 40:26](<../_media/v3_087_40m26s.jpg>)

**[41:10](https://youtu.be/OWmC6K1O6lo?t=2470)**

![Scale Sets Availability Sets and Azure Virtual Desktop 41:10](<../_media/v3_088_41m10s.jpg>)

**[41:22](https://youtu.be/OWmC6K1O6lo?t=2482)**

![Scale Sets Availability Sets and Azure Virtual Desktop 41:22](<../_media/v3_089_41m22s.jpg>)
