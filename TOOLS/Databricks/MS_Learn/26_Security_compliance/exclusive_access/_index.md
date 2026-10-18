---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/exclusive_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model exclusive access

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to model exclusive access in Databricks using role-based access control (RBAC), so users must assume a role to access sensitive data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/exclusive-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Exclusive access is a pattern that makes data access **opt-in** rather than ambient. With regular Unity Catalog permissions, permissions follow the user: a user accumulates permissions over time and carries them everywhere, so their access is the sum of the permissions they have been granted directly and the permissions they inherit from all the groups they are a member of. The exclusive access pattern lets customers model access to sensitive data as requiring a deliberate action — a user must actively assume a role to reach the data, rather than having standing access to it. This prevents them from accessing the data as their own identity and from mixing data across use cases, clinical trials, projects, or clients.

![Exclusive access example: User 1 can assume the Study 1 group or the Study 2 group. Acting as their own identity, User 1 cannot query either study's data. Acting as the Study 1 group, User 1 can query only Study 1 data; acting as the Study 2 group, only Study 2 data.](<../../_media/exclusive_access_model_example_de270c_c84af2.png>)

To help describe this pattern, we use two terms for the distinct identities involved. These are explanatory labels, not formal Azure Databricks terminology:

- **Access role**: a group with no members that holds permissions on the sensitive data. Users assume this role to access the data. The access role must stay empty: any member of the access role inherits its permissions directly and can reach the sensitive data *without* assuming the role, which defeats exclusive access. In Azure Databricks, an access role is implemented as a group.
- **Member group**: a group whose members are the users allowed to assume the access role. Granting Assume on the access role to the member group lets all of its members assume the role. A member group is a convenience, not a requirement — you can also grant Assume directly to individual users or service principals. It saves you from managing Assume grants one principal at a time.

Once configured, users assume the access role through any of the supported methods: the role switcher, dedicated access mode clusters assigned to a group, the CLI, the API, or third-party BI tools. See [Switch roles](<../switch_roles.md>).

Azure Databricks supports two approaches for creating the access role. Select the one that best fits how your organization manages identities:

- **Account-local access role**: Create a Azure Databricks account-local group as the access role. Best when creating a group in Azure Databricks is simpler than creating a new Microsoft Entra ID group (for example, when Microsoft Entra ID changes require an IT ticket or internal review).
- **Access role synced from Microsoft Entra ID**: Use an empty Microsoft Entra ID group as the access role, synced to Azure Databricks via SCIM. Best when you already manage groups in Microsoft Entra ID and prefer to keep all group lifecycle there.

## Sections (read in order)

1. [Requirements + Approach 1: Account-local access role](<01_Requirements_Approach_1_Account_lo.md>)
2. [Approach 2: Access role synced from Microsoft Entra ID](<02_Approach_2_Access_role_synced_from.md>)
3. [Next steps](<03_Next_steps.md>)
