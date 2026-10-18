---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/09_virtual_machines_and_cloud_shell_demo"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/OWmC6K1O6lo?t=1900"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Virtual Machines and the Cloud Shell Demo

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Demo - Create a Resource (VM) in the Portal](<08_demo_create_a_vm_in_the_portal.md>) · [Scale Sets Availability Sets and Azure Virtual Desktop →](<10_scale_sets_availability_sets_and_virtual_desktop.md>)

<!-- explainer:start -->
> Azure Virtual Machines as IaaS, and creating a VM plus web server extension with Cloud Shell instead of the portal.
>
> From the Microsoft AZ-900 video "Azure architecture and networking" ([31:40-38:10](https://youtu.be/OWmC6K1O6lo?t=1900)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Azure Virtual Machines

VMs are **IaaS**: virtualized servers you configure like a physical computer. Choose them when you need **full control of the OS**, custom software or customizable deployment configuration. No hardware to buy or maintain, but you still handle setup, updates and maintenance of the software on the VM.

## Demo: create a VM from Cloud Shell

Same scenario as the Microsoft Learn exercise ("Intro Azure" resource group):

1. Create a resource group.
2. Create the VM with one command (resource group, VM name, size, public IP, image, username, location) - done in under a minute. The output shows operation ID, location, private and public IP, and resource group.
3. Add an **extension** with `az vm extension set` (resource group, VM name, **custom script**, location of the script on GitHub) to install a web server package.
4. Verify in the portal: the resource group contains VM, disk, NSG, public IP, network interface and virtual network. After deployment you can change the VM size under *availability and scale*.

**Portal vs CLI/PowerShell:** both are powerful; the shell is much faster and repeatable but you need to know the commands (not required for the exam).

## Check yourself

1. Which service model is Azure VM? *(IaaS)*
2. What is a VM extension used for in the demo? *(run a custom script to install a web server)*
3. Which is faster for repeat deployments - portal or CLI? *(CLI/PowerShell)*

## Slides and screenshots (17)

**[32:06](https://youtu.be/OWmC6K1O6lo?t=1926)**

![Virtual Machines and the Cloud Shell Demo 32:06](<../_media/v3_067_32m06s.jpg>)

**[33:20](https://youtu.be/OWmC6K1O6lo?t=2000)**

![Virtual Machines and the Cloud Shell Demo 33:20](<../_media/v3_068_33m20s.jpg>)

**[33:36](https://youtu.be/OWmC6K1O6lo?t=2016)**

![Virtual Machines and the Cloud Shell Demo 33:36](<../_media/v3_069_33m36s.jpg>)

**[33:46](https://youtu.be/OWmC6K1O6lo?t=2026)**

![Virtual Machines and the Cloud Shell Demo 33:46](<../_media/v3_070_33m46s.jpg>)

**[33:58](https://youtu.be/OWmC6K1O6lo?t=2038)**

![Virtual Machines and the Cloud Shell Demo 33:58](<../_media/v3_071_33m58s.jpg>)

**[34:06](https://youtu.be/OWmC6K1O6lo?t=2046)**

![Virtual Machines and the Cloud Shell Demo 34:06](<../_media/v3_072_34m06s.jpg>)

**[34:22](https://youtu.be/OWmC6K1O6lo?t=2062)**

![Virtual Machines and the Cloud Shell Demo 34:22](<../_media/v3_073_34m22s.jpg>)

**[35:10](https://youtu.be/OWmC6K1O6lo?t=2110)**

![Virtual Machines and the Cloud Shell Demo 35:10](<../_media/v3_074_35m10s.jpg>)

**[35:32](https://youtu.be/OWmC6K1O6lo?t=2132)**

![Virtual Machines and the Cloud Shell Demo 35:32](<../_media/v3_075_35m32s.jpg>)

**[35:48](https://youtu.be/OWmC6K1O6lo?t=2148)**

![Virtual Machines and the Cloud Shell Demo 35:48](<../_media/v3_076_35m48s.jpg>)

**[36:28](https://youtu.be/OWmC6K1O6lo?t=2188)**

![Virtual Machines and the Cloud Shell Demo 36:28](<../_media/v3_077_36m28s.jpg>)

**[36:46](https://youtu.be/OWmC6K1O6lo?t=2206)**

![Virtual Machines and the Cloud Shell Demo 36:46](<../_media/v3_078_36m46s.jpg>)

**[36:56](https://youtu.be/OWmC6K1O6lo?t=2216)**

![Virtual Machines and the Cloud Shell Demo 36:56](<../_media/v3_079_36m56s.jpg>)

**[37:02](https://youtu.be/OWmC6K1O6lo?t=2222)**

![Virtual Machines and the Cloud Shell Demo 37:02](<../_media/v3_080_37m02s.jpg>)

**[37:16](https://youtu.be/OWmC6K1O6lo?t=2236)**

![Virtual Machines and the Cloud Shell Demo 37:16](<../_media/v3_081_37m16s.jpg>)

**[37:40](https://youtu.be/OWmC6K1O6lo?t=2260)**

![Virtual Machines and the Cloud Shell Demo 37:40](<../_media/v3_082_37m40s.jpg>)

**[38:06](https://youtu.be/OWmC6K1O6lo?t=2286)**

![Virtual Machines and the Cloud Shell Demo 38:06](<../_media/v3_083_38m06s.jpg>)
