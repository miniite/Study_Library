---
id: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services/07_resources_groups_subscriptions_management_groups"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/02_Architecture_and_Services"
tools: ["Azure"]
source: "https://youtu.be/OWmC6K1O6lo?t=1140"
license: "Microsoft AZ-900 training videos (c) Microsoft - personal study notes and screenshots, do not redistribute"
---

# Resources Resource Groups Subscriptions and Management Groups

[↑ Azure Architecture and Services](<_index.md>) · [AZ-900 hub](<../_index.md>) · [← Regions Availability Zones and Region Pairs](<06_regions_zones_and_pairs.md>) · [Demo - Create a Resource (VM) in the Portal →](<08_demo_create_a_vm_in_the_portal.md>)

<!-- explainer:start -->
> The four-level Azure management hierarchy and the rules for resource groups, subscriptions and management groups.
>
> From the Microsoft AZ-900 video "Azure architecture and networking" ([19:00-25:40](https://youtu.be/OWmC6K1O6lo?t=1140)); notes written for study, screenshots taken from the video.
<!-- explainer:end -->

## Hierarchy (top to bottom)

**Management groups -> Subscriptions -> Resource groups -> Resources**. Settings and policies applied higher up are **inherited** downward.

## Resource

The basic building block - anything you create or deploy: VMs, virtual networks, databases, AI/cognitive services.

## Resource group

A logical container for resources.

- Every resource must be in a resource group, and in **only one** at a time (some can be moved; they then leave the original group).
- Resource groups **cannot be nested**.
- Actions on a group apply to everything in it: **deleting the group deletes all its resources**; granting/denying access to the group does the same for its resources.
- Plan the structure: e.g. a temporary dev environment in one group can be removed in one step.

## Subscription

The unit of **management, billing and scale**. An account needs one but can have many. Two boundaries:

- **Billing boundary** - separate reports and invoices per subscription.
- **Access-management boundary** - access policies applied per subscription (e.g. one per department).

## Management groups

Containers for **subscriptions** giving enterprise-level governance across many subscriptions (multiple apps/teams/regions). Subscriptions inherit conditions applied to their management group.

- A directory supports up to **10,000** management groups.
- The tree supports up to **six levels** of depth (not counting the root or subscription level).
- Each management group and subscription has **only one parent**.

## Check yourself

1. Can a resource be in two resource groups? *(no)*
2. Can resource groups be nested? *(no)*
3. What happens to resources when you delete their resource group? *(they are deleted)*
4. Max depth of a management-group tree? *(six levels)*

## Slides and screenshots (6)

**[19:08](https://youtu.be/OWmC6K1O6lo?t=1148)**

![Resources Resource Groups Subscriptions and Management Groups 19:08](<../_media/v3_037_19m08s.jpg>)

**[19:46](https://youtu.be/OWmC6K1O6lo?t=1186)**

![Resources Resource Groups Subscriptions and Management Groups 19:46](<../_media/v3_038_19m46s.jpg>)

**[21:50](https://youtu.be/OWmC6K1O6lo?t=1310)**

![Resources Resource Groups Subscriptions and Management Groups 21:50](<../_media/v3_039_21m50s.jpg>)

**[23:44](https://youtu.be/OWmC6K1O6lo?t=1424)**

![Resources Resource Groups Subscriptions and Management Groups 23:44](<../_media/v3_040_23m44s.jpg>)

**[24:24](https://youtu.be/OWmC6K1O6lo?t=1464)**

![Resources Resource Groups Subscriptions and Management Groups 24:24](<../_media/v3_041_24m24s.jpg>)

**[25:00](https://youtu.be/OWmC6K1O6lo?t=1500)**

![Resources Resource Groups Subscriptions and Management Groups 25:00](<../_media/v3_042_25m00s.jpg>)
