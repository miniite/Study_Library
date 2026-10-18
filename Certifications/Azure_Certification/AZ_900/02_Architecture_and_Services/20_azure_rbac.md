---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/20_azure_rbac"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/EDE7auxyeX8?t=2160"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Azure Role-Based Access Control

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← External Identities B2B B2C and Conditional Access](<19_external_identities_and_conditional_access.md>) · [Defense in Depth Zero Trust and Defender for Cloud →](<21_defense_in_depth_zero_trust_and_defender.md>)

<!-- explainer:start -->
> Azure RBAC, least privilege and the four fundamental roles (Owner, Contributor, Reader, User Access Administrator).
>
> From the Microsoft AZ-900 video "Azure storage and identity" ([36:00-38:40](https://youtu.be/EDE7auxyeX8?t=2160)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Azure RBAC

**Role-based access control** manages who can do what on Azure resources: permissions to perform operations plus the **scope** they apply to (management group, subscription, resource group, resource). Over **70 built-in roles**; you can create **custom roles**.

**Principle of least privilege:** grant only the access needed at the narrowest scope - e.g. read access to one blob, not write access and not read access to other blobs.

## Four fundamental roles

| Role | Can do |
|---|---|
| **Owner** | Full control; manage access and delegate it |
| **Contributor** | Create and manage resources, **but not manage access** |
| **Reader** | View resources only |
| **User Access Administrator** | Manage user access to Azure resources |

## Check yourself

1. Which role can create resources but not grant access? *(Contributor)*
2. Which role can delegate access to others besides User Access Administrator? *(Owner)*
3. What is least privilege? *(minimum access, at minimum scope, needed for the task)*

## Slides and screenshots (1)

**[36:22](https://youtu.be/EDE7auxyeX8?t=2182)**

![Azure Role-Based Access Control 36:22](<../_media/v4_064_36m22s.jpg>)
