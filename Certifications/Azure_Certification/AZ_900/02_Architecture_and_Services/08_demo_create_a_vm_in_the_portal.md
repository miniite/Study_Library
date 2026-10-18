---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/08_demo_create_a_vm_in_the_portal"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/OWmC6K1O6lo?t=1540"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Demo - Create a Resource (VM) in the Portal

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Resources Resource Groups Subscriptions and Management Groups](<07_resources_groups_subscriptions_management_groups.md>) · [Virtual Machines and the Cloud Shell Demo →](<09_virtual_machines_and_cloud_shell_demo.md>)

<!-- explainer:start -->
> Walkthrough of creating an Azure virtual machine in the portal: basics, tags, review, deployment, template and the resulting resources.
>
> From the Microsoft AZ-900 video "Azure architecture and networking" ([25:40-31:40](https://youtu.be/OWmC6K1O6lo?t=1540)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Steps shown

1. Search for the service (here Virtual machines) and choose **Create**. The same "+" Create pattern applies to nearly every resource.
2. **Basics:** pick the **subscription** (billing boundary), **resource group** (logical grouping), the VM **name** and the **region** - ideally close to your users. The estimated monthly cost updates once the region is set.
3. Pick availability options/zones, the **image** and **size**, set a username and password (needed later for remote desktop), choose inbound ports, and optionally bring your own licence to save cost.
4. Further tabs: **disks**, **networking**, **management** (e.g. Microsoft Defender), **monitoring** (alerts), **advanced** (extensions), **tags** (name/value pairs for billing and filtering, e.g. department = IT).
5. **Review + create** - validation passes, final price shown, click **Create** (takes a few minutes).

## What deployment creates

The deployment shows a template; use **Redeploy** or download the template (an ARM template - see the governance session). The VM came with five related resources created together: **network interface, public IP address, network security group, disk, virtual network** - six resources in the group including the VM itself.

## Takeaway

Always choose: resource type, subscription, resource group, region (for most resources), then the type-specific settings.

## Check yourself

1. Which two choices decide billing and logical grouping of a new VM? *(subscription and resource group)*
2. Name three resources created along with the VM. *(NIC, public IP, NSG, disk, VNet)*
3. How do you recreate the same deployment later? *(redeploy using the template)*

## Slides and screenshots (24)

**[25:46](https://youtu.be/OWmC6K1O6lo?t=1546)**

![Demo - Create a Resource (VM) in the Portal 25:46](<../_media/v3_043_25m46s.jpg>)

**[26:00](https://youtu.be/OWmC6K1O6lo?t=1560)**

![Demo - Create a Resource (VM) in the Portal 26:00](<../_media/v3_044_26m00s.jpg>)

**[26:06](https://youtu.be/OWmC6K1O6lo?t=1566)**

![Demo - Create a Resource (VM) in the Portal 26:06](<../_media/v3_045_26m06s.jpg>)

**[26:16](https://youtu.be/OWmC6K1O6lo?t=1576)**

![Demo - Create a Resource (VM) in the Portal 26:16](<../_media/v3_046_26m16s.jpg>)

**[26:30](https://youtu.be/OWmC6K1O6lo?t=1590)**

![Demo - Create a Resource (VM) in the Portal 26:30](<../_media/v3_047_26m30s.jpg>)

**[26:50](https://youtu.be/OWmC6K1O6lo?t=1610)**

![Demo - Create a Resource (VM) in the Portal 26:50](<../_media/v3_048_26m50s.jpg>)

**[26:56](https://youtu.be/OWmC6K1O6lo?t=1616)**

![Demo - Create a Resource (VM) in the Portal 26:56](<../_media/v3_049_26m56s.jpg>)

**[27:12](https://youtu.be/OWmC6K1O6lo?t=1632)**

![Demo - Create a Resource (VM) in the Portal 27:12](<../_media/v3_050_27m12s.jpg>)

**[27:44](https://youtu.be/OWmC6K1O6lo?t=1664)**

![Demo - Create a Resource (VM) in the Portal 27:44](<../_media/v3_051_27m44s.jpg>)

**[27:56](https://youtu.be/OWmC6K1O6lo?t=1676)**

![Demo - Create a Resource (VM) in the Portal 27:56](<../_media/v3_052_27m56s.jpg>)

**[28:00](https://youtu.be/OWmC6K1O6lo?t=1680)**

![Demo - Create a Resource (VM) in the Portal 28:00](<../_media/v3_053_28m00s.jpg>)

**[28:04](https://youtu.be/OWmC6K1O6lo?t=1684)**

![Demo - Create a Resource (VM) in the Portal 28:04](<../_media/v3_054_28m04s.jpg>)

**[28:20](https://youtu.be/OWmC6K1O6lo?t=1700)**

![Demo - Create a Resource (VM) in the Portal 28:20](<../_media/v3_055_28m20s.jpg>)

**[28:24](https://youtu.be/OWmC6K1O6lo?t=1704)**

![Demo - Create a Resource (VM) in the Portal 28:24](<../_media/v3_056_28m24s.jpg>)

**[28:42](https://youtu.be/OWmC6K1O6lo?t=1722)**

![Demo - Create a Resource (VM) in the Portal 28:42](<../_media/v3_057_28m42s.jpg>)

**[28:54](https://youtu.be/OWmC6K1O6lo?t=1734)**

![Demo - Create a Resource (VM) in the Portal 28:54](<../_media/v3_058_28m54s.jpg>)

**[28:58](https://youtu.be/OWmC6K1O6lo?t=1738)**

![Demo - Create a Resource (VM) in the Portal 28:58](<../_media/v3_059_28m58s.jpg>)

**[29:20](https://youtu.be/OWmC6K1O6lo?t=1760)**

![Demo - Create a Resource (VM) in the Portal 29:20](<../_media/v3_060_29m20s.jpg>)

**[29:38](https://youtu.be/OWmC6K1O6lo?t=1778)**

![Demo - Create a Resource (VM) in the Portal 29:38](<../_media/v3_061_29m38s.jpg>)

**[30:20](https://youtu.be/OWmC6K1O6lo?t=1820)**

![Demo - Create a Resource (VM) in the Portal 30:20](<../_media/v3_062_30m20s.jpg>)

**[30:50](https://youtu.be/OWmC6K1O6lo?t=1850)**

![Demo - Create a Resource (VM) in the Portal 30:50](<../_media/v3_063_30m50s.jpg>)

**[31:08](https://youtu.be/OWmC6K1O6lo?t=1868)**

![Demo - Create a Resource (VM) in the Portal 31:08](<../_media/v3_064_31m08s.jpg>)

**[31:32](https://youtu.be/OWmC6K1O6lo?t=1892)**

![Demo - Create a Resource (VM) in the Portal 31:32](<../_media/v3_065_31m32s.jpg>)

**[31:38](https://youtu.be/OWmC6K1O6lo?t=1898)**

![Demo - Create a Resource (VM) in the Portal 31:38](<../_media/v3_066_31m38s.jpg>)
