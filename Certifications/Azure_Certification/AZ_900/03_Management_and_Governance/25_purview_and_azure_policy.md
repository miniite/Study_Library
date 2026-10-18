---
id: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance/25_purview_and_azure_policy"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/03_Management_and_Governance"
tools: ["Azure"]
source: "https://youtu.be/dHdvHqKCPHw?t=1045"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Microsoft Purview and Azure Policy

[↑ Management and Governance](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Tags for Organizing Resources](<24_tags_for_organizing_resources.md>) · [Resource Locks and the Locks Demo →](<26_resource_locks.md>)

<!-- explainer:start -->
> Microsoft Purview for data governance and Azure Policy for enforcing resource standards.
>
> From the Microsoft AZ-900 video "Azure management and governance" ([17:25-20:25](https://youtu.be/dHdvHqKCPHw?t=1045)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Microsoft Purview

A family of **data governance, risk and compliance** solutions to govern, protect and manage your **entire data estate**. Combines the former **Azure Purview** and **Microsoft 365 compliance** solutions into one brand. Gives visibility into assets across on-premises, multi-cloud and SaaS (Azure storage, Power BI, SQL/Hive databases, Amazon S3 and more), manages **sensitive data** across clouds, apps and endpoints, and provides **access policies** across data systems.

## Azure Policy

Create and assign **policies** that control, audit and manage resources so they stay compliant with **corporate standards** (e.g. allowed regions, allowed VM sizes).

- Policies can be grouped into **initiatives** (sets of related policies; the video's captions say "initiators").
- Evaluates resources, **identifies non-compliant ones**, and can **prevent** creation of non-compliant resources.
- Assignable at any scope (management group, subscription, resource group, resource) and **inherited** downward: a policy on a resource group applies to all resources created in it.

## Check yourself

1. What is a group of related policies called? *(an initiative)*
2. Can Azure Policy block a non-compliant deployment? *(yes)*
3. Which product governs data across clouds, apps and endpoints? *(Microsoft Purview)*

## Slides and screenshots (3)

**[17:40](https://youtu.be/dHdvHqKCPHw?t=1060)**

![Microsoft Purview and Azure Policy 17:40](<../_media/v5_030_17m40s.jpg>)

**[19:06](https://youtu.be/dHdvHqKCPHw?t=1146)**

![Microsoft Purview and Azure Policy 19:06](<../_media/v5_031_19m06s.jpg>)

**[20:24](https://youtu.be/dHdvHqKCPHw?t=1224)**

![Microsoft Purview and Azure Policy 20:24](<../_media/v5_032_20m24s.jpg>)
