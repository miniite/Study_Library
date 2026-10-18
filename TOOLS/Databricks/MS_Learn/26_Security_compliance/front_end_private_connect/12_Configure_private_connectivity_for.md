---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/12_Configure_private_connectivity_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Configure private connectivity for an existing workspace - Allowlist your private endpoint to workspaces with context-based ingress

[← Configure private connectivity for an existing workspace - Register your private endpoint](<11_Configure_private_connectivity_for.md>) · [Configure private connectivity for an existing workspace - Configure DNS for the general access endpoint →](<13_Configure_private_connectivity_for.md>) · section 12/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

To configure private access to workspaces using context-based ingress, an account admin must turn on **Context-Based Ingress: Workspace Private Access Policies** from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

1. In the account console, click **Security** in the sidebar.
2. Click **Context-based ingress & egress control** in the sidebar.
3. Under **Workspace level policies**, click **New workspace policy**.
4. Under **Ingress > Private Network Access**, define your private access policy.
   1. By default, all registered endpoints are allowed: **Allow access from all private endpoints**. If this is acceptable, proceed to the next step. This default includes only the first 200 registered private endpoints; if your policy requires more, contact your account team for an increase.
   2. If you want to allowlist specific registered endpoints while denying all other endpoints, uncheck **Allow access from all private endpoints** and add an allow rule.
      1. Select the identities and workspace destinations you want to allow access to (by default, all identities and destinations are allowed).
      2. For **Source type**, select **Selected private endpoints**, and select the general access private endpoint(s) you registered. The region of this private endpoint does not have to match the region of your workspace. A general access endpoint in any region can serve workspaces in any region.
      3. Click **Confirm**.
      4. You can also add **Deny rules** in your policy, which define exceptions to your allow rules.
5. When you are done configuring your private access policy, you can also configure your public access policy in **Ingress > Public Network Access**. You can disable all public IP access by unchecking **Allow access from all public IPs**. Azure Databricks recommends keeping public access enabled while testing your DNS configuration, then disabling it after DNS is finalized to enforce exclusive private connectivity.
6. Test your ingress policy in **Dry run mode** first, before switching it to **Enforced**. Dry run mode access denials are logged in the `system.access.inbound_network` system table but do not block access.
7. Make sure your **Egress** policy is correct.
8. Attach your network policy to your workspace(s). Workspaces without this general access endpoint allowlisted are not accessible through your custom URL.
9. Save your network policy. Context-based ingress policy updates take under 10 minutes to take effect.
