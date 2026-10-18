---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/manage_ingress_workspace/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/manage-ingress-workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage workspace context-based ingress policies - Requirements

[← overview](<_index.md>) · [Check denial logs →](<02_Check_denial_logs.md>) · section 1/2 of [Manage workspace context-based ingress policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Create workspace-level context-based ingress policies and attach them to Databricks workspaces to control public, private, and cross-workspace access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/manage-ingress-workspace](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/manage-ingress-workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- You must be an account admin.
- Your Azure Databricks account must be on the Premium tier.

Note

To enforce your ingress network policy on connections that can originate anywhere in the world, Databricks distributes your policy configuration to enforcement infrastructure in all Databricks regions, including regions where you do not have a workspace.

### Access network policies

Use a network policy to define ingress and egress rules for one or more workspaces. To manage network policies in your account:

1. From the [account console](https://accounts.azuredatabricks.net), click **Security**.
2. Click the **Networking** tab.
3. Under **Policies**, click **Context-based ingress & egress control**.

Workspace-level policies are defined under **Workspace level policies**.

Note

The default workspace-level policy applies to any workspace without another network policy. Databricks doesn't recommend modifying its ingress rules. Instead, create a new policy and attach it to specific workspaces.

### Create a workspace network policy

1. Click **Create new network policy**.
2. Enter a **Policy name**.
3. Click the **Ingress** tab. To set egress rules, see [Set egress rules](<../manage_network_policies/_index.md>).
4. Select a network access mode (for both public network access and private network access):
   - **Allow access from all sources**: Allow unrestricted inbound access over the internet.
   - **Restrict access based on request context**: Deny inbound access by default and allow access only through explicit **Allow rules**.

![Network policy details.](<../../_media/ingress_policy_44f55a_4d55d2.png>)

### Configure ingress rules

When you use restricted access mode:

- The policy denies access by default.
- The policy grants access only when a request matches an explicit **Allow rule**.
- **Deny rules** are exceptions to **Allow rules**. For example, you can allow a broad network range while denying access to specific identities within that range. If a request matches both an allow rule and a deny rule, the request is denied.

To configure an allow or deny rule:

1. Click **Add rule** above the **Allow rules** or **Deny rules** lists.
2. Select an access type:

   - **Workspace UI**: Allow access to the workspace UI.
   - **API**: Allow or deny access to Databricks APIs. Optionally, select specific [API scopes](https://docs.databricks.com/api/workspace/api/scopes) to narrow the rule, choosing **IN** to match only the selected scopes or **NOT IN** to match all API scopes except them. API scopes can only be specified in Allow rules, not Deny rules:
     - **All APIs**: Applies to all Databricks API calls.
     - **Apps**: Applies to Databricks Apps API endpoints.
     - **Dashboard**: Applies to Databricks dashboard API endpoints.
     - **Model serving**: Applies to model serving API endpoints.
   - **Apps runtime**: Allow access to Databricks Apps deployments.
   - **Lakebase runtime**: Allow access to Lakebase database instances. See [Lakebase Postgres](<../../08_Lakebase_Postgres/projects.md>).
3. Select an identity type:

   - **All users and service principals**: Allow access to both users and service principals.
   - **All users**: Allow access only to users in the workspace.
   - **All service principals**: Allow access only to service principals in the workspace.
   - **Selected identities**: Allow access only to specific users or service principals. Choose the identities from the **Subjects** list.

   Note

   For **Lakebase runtime** and **Apps runtime** access types, the only supported identity type is **All users and service principals**. Other identity options cannot be selected.
4. Select a network source. The available sources depend on whether you are configuring public, private, or cross-workspace access, described in the following sections.
5. Click **Save**.

Note

You can define multiple allow and deny rules to control access based on client identity, client network source, or access scope (access type).

#### Public network access

For public network access, select one of the following network sources:

- **All public IPs**: Allow access from all public IPs.
- **Selected IPs**: Allow access from only specific IPs. Enter the IPs separated by commas.

For **Deny rules** with selected IPs, choose one of the following:

- **IN**: Denies access from IPs that are in the specified network source.
- **NOT IN**: Denies access from IPs that are not in the specified network source.

#### Private network access

Note

To use context-based ingress policies for inbound private connectivity, an account admin must turn on **Context-Based Ingress: Workspace Private Access Policies** from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

For private network access, select one of the following network sources:

- **All registered private endpoints**: Allow access from all registered private endpoints.
- **Selected registered private endpoints**: Allow access from only specific registered private endpoints.

For private network access, by default all `databricks_ui_api` endpoints are allowed to the workspace, unless a deny rule with **Azure workspace Private Link** is explicitly defined. In workspace policy deny rules only, you can select:

- **Azure workspace Private Link**: Denies access to all `databricks_ui_api` endpoints.
- **All private access**: Denies access to all `databricks_ui_api` and registered endpoints.

For the relationship between a private access policy and your workspace's private access settings, see [Relationship with other controls](<../context_based_ingress/_index.md>). For end-to-end inbound Private Link setup, see [Configure inbound Private Link for workspaces](<../front_end_private_connect/_index.md>).

#### Cross-workspace access

Important

Cross-workspace access is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Cross-workspace access controls which source workspaces can reach this workspace over serverless traffic, using the same identities and allow and deny rules as other network sources. Select **Selected workspaces** as the network source and list the workspace IDs to allow.

If you leave the policy in compatibility mode, it does not govern cross-workspace ingress and the workspace's pre-existing network controls apply. To configure cross-workspace access on both the ingress and egress sides, and to review its limitations, see [Configure cross-workspace ingress access](<../cross_workspace_access.md#cross-workspace-ingress>).

### Set the enforcement mode

Dry run mode lets you test your policy and monitor inbound connections without blocking any access. When dry run mode is enabled, requests that violate the policy are logged but not blocked. For details, see [Enforcement modes](<../context_based_ingress/03_Context_based_ingress_control_core.md#enforcement-modes>).

1. Set the policy enforcement mode to **Enforced for all products** or **Dry run mode for all products**.
2. Click **Create**.

![Set policy enforcement.](<../../_media/ingress_dry_run_43b5fe_6ff7a8.png>)

### Attach a policy to workspaces

If you have updated your default policy with additional configurations, they are automatically applied to workspaces that don't have an existing network policy.

To associate your workspace with a different policy, follow these steps:

1. In the account console, click **Workspaces**.
2. Select a workspace.
3. In **Network Policy**, click **Update network policy**.
4. Select the desired network policy from the list.
5. Click **Apply policy**.

![Update network policy.](<../../_media/workspace_seg_f6f5f1_24cb49.png>)

Note

Policy changes, such as creating, updating, or attaching, typically take 10 to 15 minutes to take effect. During this window, enforcement might be inconsistent as the change propagates. Allow for this delay before relying on updated policies.

## Configure using the API or Terraform

In addition to the account console, you can configure context-based ingress policies using the Databricks REST API or Terraform. See [API and Terraform](<../context_based_ingress/_index.md>).
