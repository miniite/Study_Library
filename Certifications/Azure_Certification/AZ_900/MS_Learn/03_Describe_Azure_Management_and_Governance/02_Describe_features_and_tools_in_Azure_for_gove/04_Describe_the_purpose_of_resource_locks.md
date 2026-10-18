---
id: "Certifications/Azure_Certification/AZ_900/MS_Learn/03_Describe_Azure_Management_and_Governance/02_Describe_features_and_tools_in_Azure_for_gove/04_Describe_the_purpose_of_resource_locks"
level: 4
type: "note"
topic: "Certifications/Azure_Certification/AZ_900/MS_Learn/03_Describe_Azure_Management_and_Governance/02_Describe_features_and_tools_in_Azure_for_gove"
tools: ["Azure"]
source: "Microsoft Learn (MicrosoftDocs/learn), text CC BY 4.0, images (c) Microsoft - local personal study copy."
---

# Describe the purpose of resource locks

**L4 Advanced** · [↑ Describe features and tools in Azure for governance and compliance](<_index.md>) · Part of AZ-900 · Source: Microsoft Learn module `describe-features-tools-azure-for-governance-compliance`

A resource lock prevents resources from being accidentally deleted or changed.

Even with Azure role-based access control (Azure RBAC) policies in place, there's still a risk that people with the right level of access could delete critical cloud resources. Resource locks prevent resources from being deleted or updated, depending on the type of lock. Resource locks can be applied to individual resources, resource groups, or even an entire subscription. Resource locks are inherited, meaning that if you place a resource lock on a resource group, all of the resources within the resource group will also have the resource lock applied.

*(image not available: Diagram showing the two resource lock types, Delete and ReadOnly, with their actions and inheritance behavior.)*

## Types of resource locks

There are two types of resource locks, one that prevents users from deleting and one that prevents users from changing or deleting a resource.

 -  Delete means authorized users can still read and modify a resource, but they can't delete the resource.
 -  ReadOnly means authorized users can read a resource, but they can't delete or update the resource. Applying this lock is similar to restricting all authorized users to the permissions granted by the Reader role.

## How do I manage resource locks?

You can manage resource locks from the Azure portal, PowerShell, the Azure CLI, or from an Azure Resource Manager template.

To view, add, or delete locks in the Azure portal, go to the Locks section of any resource's Settings pane in the Azure portal.

*(image not available: A screenshot showing the resource lock control, under settings, for a storage account.)*


## How do I delete or change a locked resource?

Although locking helps prevent accidental changes, you can still make changes by following a two-step process.

To modify a locked resource, you must first remove the lock. After you remove the lock, you can apply any action you have permissions to perform. Resource locks apply regardless of RBAC permissions. Even if you're an owner of the resource, you must still remove the lock before you can perform the blocked activity.
