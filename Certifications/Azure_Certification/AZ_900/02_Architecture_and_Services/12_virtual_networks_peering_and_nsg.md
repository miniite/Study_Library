---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/12_virtual_networks_peering_and_nsg"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/OWmC6K1O6lo?t=2910"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Virtual Networks Peering and Network Security Groups

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Containers Functions and App Service](<11_containers_functions_and_app_service.md>) · [VPN Gateway ExpressRoute and Azure DNS →](<13_vpn_expressroute_and_dns.md>)

<!-- explainer:start -->
> Azure virtual networks, subnets, peering, public/private endpoints and NSG rules, with the portal demo (RDP rule, priorities).
>
> From the Microsoft AZ-900 video "Azure architecture and networking" ([48:30-56:30](https://youtu.be/OWmC6K1O6lo?t=2910)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Virtual networks and subnets

An Azure **virtual network (VNet)** lets resources (VMs, web apps, databases) communicate with each other, with internet users and with on-premises machines - think of it as an extension of your own network. You define a **private IP address range** for the VNet; it is confined to the VNet (no internet routing) and is split into **subnets**.

- **VNet peering** connects VNets over a private connection so resources can communicate as if on one network.
- **Endpoints:** **public** endpoints have public IP addresses reachable from anywhere; **private** endpoints get private IPs from the VNet address space and stay inside it.

## Network security groups (NSG)

An NSG contains **security rules** controlling inbound and outbound traffic by source/destination IP, port and protocol: **allow or deny**.

## Demo

- A VM's NSG ships with **six default rules** (three inbound, three outbound; cannot be deleted) such as allow VNet-to-VNet, allow Azure load balancer, deny everything else.
- Add your own inbound rule: choose the service (HTTPS = port 443, RDP = 3389), a **priority** and a name. **Lower number = higher priority** (rule 290 beats 300). The portal warns that opening RDP exposes the VM to the internet.
- One NSG can be attached to **multiple subnets / network interfaces**.
- With the RDP rule in place, download the RDP file and connect with the VM's username/password.

## Check yourself

1. Which rule wins: priority 290 or 300? *(290)*
2. What do an NSG's rules match on? *(source/destination IP, port, protocol)*
3. Can you delete the default NSG rules? *(no)*
4. Difference between public and private endpoints? *(public IP reachable globally vs private IP inside the VNet)*

## Slides and screenshots (18)

**[49:14](https://youtu.be/OWmC6K1O6lo?t=2954)**

![Virtual Networks Peering and Network Security Groups 49:14](<../_media/v3_097_49m14s.jpg>)

**[52:22](https://youtu.be/OWmC6K1O6lo?t=3142)**

![Virtual Networks Peering and Network Security Groups 52:22](<../_media/v3_098_52m22s.jpg>)

**[52:56](https://youtu.be/OWmC6K1O6lo?t=3176)**

![Virtual Networks Peering and Network Security Groups 52:56](<../_media/v3_099_52m56s.jpg>)

**[53:28](https://youtu.be/OWmC6K1O6lo?t=3208)**

![Virtual Networks Peering and Network Security Groups 53:28](<../_media/v3_100_53m28s.jpg>)

**[53:52](https://youtu.be/OWmC6K1O6lo?t=3232)**

![Virtual Networks Peering and Network Security Groups 53:52](<../_media/v3_101_53m52s.jpg>)

**[54:02](https://youtu.be/OWmC6K1O6lo?t=3242)**

![Virtual Networks Peering and Network Security Groups 54:02](<../_media/v3_102_54m02s.jpg>)

**[54:14](https://youtu.be/OWmC6K1O6lo?t=3254)**

![Virtual Networks Peering and Network Security Groups 54:14](<../_media/v3_103_54m14s.jpg>)

**[54:26](https://youtu.be/OWmC6K1O6lo?t=3266)**

![Virtual Networks Peering and Network Security Groups 54:26](<../_media/v3_104_54m26s.jpg>)

**[54:34](https://youtu.be/OWmC6K1O6lo?t=3274)**

![Virtual Networks Peering and Network Security Groups 54:34](<../_media/v3_105_54m34s.jpg>)

**[55:02](https://youtu.be/OWmC6K1O6lo?t=3302)**

![Virtual Networks Peering and Network Security Groups 55:02](<../_media/v3_106_55m02s.jpg>)

**[55:12](https://youtu.be/OWmC6K1O6lo?t=3312)**

![Virtual Networks Peering and Network Security Groups 55:12](<../_media/v3_107_55m12s.jpg>)

**[55:16](https://youtu.be/OWmC6K1O6lo?t=3316)**

![Virtual Networks Peering and Network Security Groups 55:16](<../_media/v3_108_55m16s.jpg>)

**[55:32](https://youtu.be/OWmC6K1O6lo?t=3332)**

![Virtual Networks Peering and Network Security Groups 55:32](<../_media/v3_109_55m32s.jpg>)

**[55:38](https://youtu.be/OWmC6K1O6lo?t=3338)**

![Virtual Networks Peering and Network Security Groups 55:38](<../_media/v3_110_55m38s.jpg>)

**[55:46](https://youtu.be/OWmC6K1O6lo?t=3346)**

![Virtual Networks Peering and Network Security Groups 55:46](<../_media/v3_111_55m46s.jpg>)

**[55:58](https://youtu.be/OWmC6K1O6lo?t=3358)**

![Virtual Networks Peering and Network Security Groups 55:58](<../_media/v3_112_55m58s.jpg>)

**[56:12](https://youtu.be/OWmC6K1O6lo?t=3372)**

![Virtual Networks Peering and Network Security Groups 56:12](<../_media/v3_113_56m12s.jpg>)

**[56:16](https://youtu.be/OWmC6K1O6lo?t=3376)**

![Virtual Networks Peering and Network Security Groups 56:16](<../_media/v3_114_56m16s.jpg>)
