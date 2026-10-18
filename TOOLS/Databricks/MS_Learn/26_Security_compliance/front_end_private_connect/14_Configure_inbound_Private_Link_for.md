---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/14_Configure_inbound_Private_Link_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Configure inbound Private Link for workspaces with managed disaster recovery

[← Configure private connectivity for an existing workspace - Configure DNS for the general access endpoint](<13_Configure_private_connectivity_for.md>) · [Custom DNS configuration →](<15_Custom_DNS_configuration.md>) · section 14/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

To configure private access to workspaces using context-based ingress, an account admin must turn on **Context-Based Ingress: Workspace Private Access Policies** from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

Workspaces with managed disaster recovery (see [Managed disaster recovery](<../../25_Administration/managed_disaster_recovery/_index.md>)) use your custom URL as their stable workspace URL, in the form `<my-custom-url>.azuredatabricks.net/?c=stable_connection_id`. This stable URL can serve both your primary and secondary workspaces.

To configure inbound Private Link for these workspaces:

1. DNS resolve your custom URL to a registered General Access endpoint.
2. Using context-based ingress, allowlist this endpoint to both your primary and secondary workspaces.
3. Create a failover General Access endpoint in another region, to be used if the primary region becomes unavailable. Azure Databricks recommends, but doesn't require, creating it in the same region as your secondary workspace.
4. Using context-based ingress, allowlist this failover endpoint to both primary and secondary workspaces.
5. Repeat steps 3 and 4 in as many additional regions as you'd like.

How failover behaves:

- **Primary workspace down, primary endpoint still available**: Your stable URL automatically continues to serve your secondary workspace through the primary endpoint. This works because a General Access endpoint in any region can serve workspaces in any region.
- **Entire primary region down**: You must resolve your custom URL to another allowlisted General Access endpoint from steps 3–4.

If your custom URL also serves workspaces *without* managed disaster recovery, make sure their context-based ingress policies also allow the failover endpoint(s), so access is preserved when the active endpoint changes.

Note

For Private Link Stable URLs, if you are unable to log in to the new primary workspace after a failover, restart your browser to clear any cached data and try again.
