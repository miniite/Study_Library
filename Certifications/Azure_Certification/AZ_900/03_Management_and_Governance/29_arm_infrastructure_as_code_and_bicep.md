---
id: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance/29_arm_infrastructure_as_code_and_bicep"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance"
tools: ["Azure"]
source: "https://youtu.be/dHdvHqKCPHw?t=1910"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Azure Resource Manager Infrastructure as Code and Bicep

[↑ Management and Governance](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Management Tools - Portal Cloud Shell PowerShell CLI and Arc](<28_management_tools_portal_shells_and_arc.md>) · [Azure Advisor Service Health and Azure Monitor →](<30_azure_advisor_service_health_and_monitor.md>)

<!-- explainer:start -->
> Azure Resource Manager as the single management layer, infrastructure as code, ARM templates and Bicep.
>
> From the Microsoft AZ-900 video "Azure management and governance" ([31:50-36:59](https://youtu.be/dHdvHqKCPHw?t=1910)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Azure Resource Manager (ARM)

The **deployment and management service** for Azure: create, update and delete resources. Every request from any tool (portal, CLI, PowerShell, SDKs, REST) goes to ARM, which performs **authentication and authorization**, then forwards the request to the right Azure service. Because everything uses a single API, results and capabilities are **consistent across tools**.

## Infrastructure as code (IaC)

Define infrastructure in code instead of manual setup: fewer errors, repeatable, version-controlled and testable, easy to share and scale/duplicate.

## ARM templates

**JSON** files describing resources and their desired state; ARM validates them before deployment and creates resources (e.g. 50 instances at once) correctly connected, even running PowerShell/CLI scripts before or after. Declarative: you state the desired result, the template does the rest.

## Bicep

Alternative, simpler **declarative syntax** for ARM templates, treated like application code:
- Reference parameters and variables directly; use a resource's **symbolic name** instead of complex `reference()` calls.
- Automatically detects most dependencies.
- All resource types, API versions and properties are valid in Bicep.
- The slide compares storage-account deployment: the JSON needs roughly twice the code of Bicep.

## Check yourself

1. Which layer processes every Azure management request? *(Azure Resource Manager)*
2. Two ways to write ARM templates? *(JSON and Bicep)*
3. Why is IaC more reliable than manual setup? *(consistent, repeatable, version-controlled)*

## Slides and screenshots (7)

**[32:46](https://youtu.be/dHdvHqKCPHw?t=1966)**

![Azure Resource Manager Infrastructure as Code and Bicep 32:46](<../_media/v5_050_32m46s.jpg>)

**[33:08](https://youtu.be/dHdvHqKCPHw?t=1988)**

![Azure Resource Manager Infrastructure as Code and Bicep 33:08](<../_media/v5_051_33m08s.jpg>)

**[34:00](https://youtu.be/dHdvHqKCPHw?t=2040)**

![Azure Resource Manager Infrastructure as Code and Bicep 34:00](<../_media/v5_052_34m00s.jpg>)

**[35:16](https://youtu.be/dHdvHqKCPHw?t=2116)**

![Azure Resource Manager Infrastructure as Code and Bicep 35:16](<../_media/v5_053_35m16s.jpg>)

**[35:38](https://youtu.be/dHdvHqKCPHw?t=2138)**

![Azure Resource Manager Infrastructure as Code and Bicep 35:38](<../_media/v5_054_35m38s.jpg>)

**[36:42](https://youtu.be/dHdvHqKCPHw?t=2202)**

![Azure Resource Manager Infrastructure as Code and Bicep 36:42](<../_media/v5_055_36m42s.jpg>)

**[36:54](https://youtu.be/dHdvHqKCPHw?t=2214)**

![Azure Resource Manager Infrastructure as Code and Bicep 36:54](<../_media/v5_056_36m54s.jpg>)
