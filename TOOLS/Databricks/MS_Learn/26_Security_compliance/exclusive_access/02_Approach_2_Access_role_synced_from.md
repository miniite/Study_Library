---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/exclusive_access/02_Approach_2_Access_role_synced_from"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model exclusive access - Approach 2: Access role synced from Microsoft Entra ID

[← Requirements + Approach 1: Account-local access role](<01_Requirements_Approach_1_Account_lo.md>) · [Next steps →](<03_Next_steps.md>) · section 2/3 of [Model exclusive access](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to model exclusive access in Databricks using role-based access control (RBAC), so users must assume a role to access sensitive data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this approach to manage the access role in Microsoft Entra ID and sync it to Azure Databricks using SCIM, rather than creating a separate Azure Databricks-managed access role. Both the access role and the member group originate in Microsoft Entra ID.

![Identity provider-synced access role: an empty IdP group synced to Databricks serves as the access role, with an IdP member group granted Assume permission on it.](<../../_media/exclusive_access_idp_synced_27b97b_4065bf.png>)

In this approach:

- The **access role** is an empty Microsoft Entra ID group synced to Azure Databricks and granted permissions on the sensitive data.
- The **member group** is an existing Microsoft Entra ID group whose members are the users allowed to assume the access role. You grant the member group Assume on the access role, so all of its members automatically inherit Assume.

Note

The access role must remain empty in Microsoft Entra ID. Members added to the access role in Microsoft Entra ID are synced to Azure Databricks and inherit the role's permissions directly, which means they can access the sensitive data without needing to assume the role. This breaks the exclusive access model.

### Step 1: Set up groups in Microsoft Entra ID

How you set up the groups depends on whether you are starting fresh or repurposing an existing Microsoft Entra ID group that already has permissions in Azure Databricks.

#### Fresh setup

In your identity provider:

1. Create an empty group to serve as the access role. For example: `role-clinical-trial-1-ds`.
2. Identify or create the member group whose members should be able to assume the access role. For example: `clinical-trial-1-ds`.
3. Sync both groups to Azure Databricks using your SCIM connector. See [Sync users and groups from Microsoft Entra ID using SCIM](<../../25_Administration/scim.md>).

#### Repurpose existing

Use this variant if you already have a group synced from Microsoft Entra ID whose members have been granted permissions to the sensitive data in Azure Databricks. Repurposing the existing group as the access role avoids re-granting all of its permissions to a new group.

In your identity provider:

1. Create a new Microsoft Entra ID group to serve as the member group. For example, if your existing group is `clinical-trial-1-ds`, create `clinical-trial-1-ds-members`.
2. Move all members of the existing Microsoft Entra ID group into the new member group.
3. The existing Microsoft Entra ID group is now empty in Microsoft Entra ID and becomes the access role. Because it retains its existing Azure Databricks permissions, you can skip Step 3 below.
4. Sync both groups to Azure Databricks using your SCIM connector. See [Sync users and groups from Microsoft Entra ID using SCIM](<../../25_Administration/scim.md>).

### Step 2: Assign both groups to your workspace

Assign both the access role and the member group to the workspaces where they should be available. See [Assign a group to a workspace](<../../25_Administration/manage_groups/_index.md>).

### Step 3: Grant access to data and workspace assets

Note

If you repurposed an existing Microsoft Entra ID group in Step 1, the access role already has its Azure Databricks permissions and you can skip this step.

Grant the **access role** permissions on your sensitive data and workspace assets, following the same steps as Approach 1, Step 2.

### Step 4: Grant Assume permission to the member group

Grant the **member group** the Assume permission on the **access role**. All members of the member group automatically inherit Assume. See [Manage permissions on a group](<../../25_Administration/manage_groups/_index.md>).

### Step 5: Users assume the role

Members of the member group can assume the access role. See [Switch roles](<../switch_roles.md>) for the available methods.
