---
id: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance/24_tags_for_organizing_resources"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance"
tools: ["Azure"]
source: "https://youtu.be/dHdvHqKCPHw?t=930"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Tags for Organizing Resources

[↑ Management and Governance](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Pricing Calculator and Cost Management](<23_pricing_calculator_and_cost_management.md>) · [Microsoft Purview and Azure Policy →](<25_purview_and_azure_policy.md>)

<!-- explainer:start -->
> How subscriptions, resource groups and tags organize resources, and the key fact that tags are not inherited.
>
> From the Microsoft AZ-900 video "Azure management and governance" ([15:30-17:25](https://youtu.be/dHdvHqKCPHw?t=930)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Organizing for cost and governance

As cloud use grows, structure helps you understand usage and manage cost:

- Separate **subscriptions** for related resources/billing.
- **Resource groups** for interconnected resources.
- **Resource tags**: metadata as a **name:value pair**, e.g. `department : IT`. A resource can have **one or more tags**. Used to filter and report cost by department, environment, project, etc.

**Tags are not inherited.** A tag on a subscription or resource group does not automatically appear on the resources inside, so you can design different tag schemas at each level (use Azure Policy if you want to enforce/copy tags).

## Check yourself

1. What does a tag consist of? *(name and value)*
2. Are tags inherited from resource group to resource? *(no)*
3. Name a use for tags. *(filtering/cost reporting by department or project)*

## Slides and screenshots (3)

**[16:10](https://youtu.be/dHdvHqKCPHw?t=970)**

![Tags for Organizing Resources 16:10](<../_media/v5_027_16m10s.jpg>)

**[16:28](https://youtu.be/dHdvHqKCPHw?t=988)**

![Tags for Organizing Resources 16:28](<../_media/v5_028_16m28s.jpg>)

**[17:18](https://youtu.be/dHdvHqKCPHw?t=1038)**

![Tags for Organizing Resources 17:18](<../_media/v5_029_17m18s.jpg>)
