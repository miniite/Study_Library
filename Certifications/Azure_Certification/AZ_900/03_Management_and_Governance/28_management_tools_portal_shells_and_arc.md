---
id: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance/28_management_tools_portal_shells_and_arc"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance"
tools: ["Azure"]
source: "https://youtu.be/dHdvHqKCPHw?t=1590"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Management Tools - Portal Cloud Shell PowerShell CLI and Arc

[↑ Management and Governance](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Service Trust Portal](<27_service_trust_portal.md>) · [Azure Resource Manager Infrastructure as Code and Bicep →](<29_arm_infrastructure_as_code_and_bicep.md>)

<!-- explainer:start -->
> The tools for working with Azure (portal, Cloud Shell, PowerShell, CLI) and Azure Arc for hybrid and multi-cloud management.
>
> From the Microsoft AZ-900 video "Azure management and governance" ([26:30-31:50](https://youtu.be/dHdvHqKCPHw?t=1590)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Interacting with Azure

| Tool | Notes |
|---|---|
| **Azure portal** | Web UI; built resilient across data centers, close to users, updated continuously without going offline for maintenance |
| **Azure Cloud Shell** | Browser-based shell (PowerShell or Bash/CLI); no local install; authenticated with your Azure credentials |
| **Azure PowerShell** | Runs **cmdlets** that call the Azure REST API; for developers, DevOps and IT pros |
| **Azure CLI** | Same functionality with Bash-style commands; installs on Windows, Linux, macOS or runs in Cloud Shell |

Use whichever you know. **You do not need to write commands for AZ-900.**

## Azure Arc

Extends Azure management and governance to **on-premises and multi-cloud** resources. It projects non-Azure resources (VMs, **Kubernetes clusters**, databases) into **Azure Resource Manager** so you manage them as if they ran in Azure, using Azure management services (policy, monitoring, etc.) and the portal, CLI, PowerShell or REST API.

## Check yourself

1. Which service manages servers outside Azure through Azure tooling? *(Azure Arc)*
2. Does Cloud Shell need local installation? *(no)*
3. What do PowerShell cmdlets call under the hood? *(the Azure REST API)*

## Slides and screenshots (7)

**[26:32](https://youtu.be/dHdvHqKCPHw?t=1592)**

![Management Tools - Portal Cloud Shell PowerShell CLI and Arc 26:32](<../_media/v5_043_26m32s.jpg>)

**[26:46](https://youtu.be/dHdvHqKCPHw?t=1606)**

![Management Tools - Portal Cloud Shell PowerShell CLI and Arc 26:46](<../_media/v5_044_26m46s.jpg>)

**[27:24](https://youtu.be/dHdvHqKCPHw?t=1644)**

![Management Tools - Portal Cloud Shell PowerShell CLI and Arc 27:24](<../_media/v5_045_27m24s.jpg>)

**[30:04](https://youtu.be/dHdvHqKCPHw?t=1804)**

![Management Tools - Portal Cloud Shell PowerShell CLI and Arc 30:04](<../_media/v5_046_30m04s.jpg>)

**[31:04](https://youtu.be/dHdvHqKCPHw?t=1864)**

![Management Tools - Portal Cloud Shell PowerShell CLI and Arc 31:04](<../_media/v5_047_31m04s.jpg>)

**[31:42](https://youtu.be/dHdvHqKCPHw?t=1902)**

![Management Tools - Portal Cloud Shell PowerShell CLI and Arc 31:42](<../_media/v5_048_31m42s.jpg>)

**[31:48](https://youtu.be/dHdvHqKCPHw?t=1908)**

![Management Tools - Portal Cloud Shell PowerShell CLI and Arc 31:48](<../_media/v5_049_31m48s.jpg>)
