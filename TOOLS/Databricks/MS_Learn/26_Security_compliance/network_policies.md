---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/network_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/network-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is serverless egress control?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/network-policies)

<!-- explainer:start -->
> **From Microsoft Learn** - Manage outbound network connections from serverless compute with serverless egress control policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/network-policies](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/network-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature requires the [Premium tier](https://databricks.com/product/pricing/platform-addons).

In Azure China, serverless egress control is available only in the China North 3 region. Your workspace must be in China North 3.

Serverless egress control manages outbound network connections from your serverless compute resources.

For ingress control, see [Context-based ingress control](<context_based_ingress/_index.md>).

Serverless egress control strengthens your security posture by allowing you to manage outbound connections from your serverless workloads, reducing the risk of data exfiltration.

Using network policies, you can:

- **Enforce deny-by-default posture**: Control outbound access with granular precision by enabling a deny-by-default policy for internet, cloud storage, and Databricks API connections.
- **Simplify management**: Define a consistent egress control posture for all your serverless workloads across multiple serverless products.
- **Easily manage at scale**: Centrally manage your posture across multiple workspaces and enforce a default policy for your Databricks account.
- **Safely implement policies**: Mitigate risk by evaluating the effects of any new policy first in dry-run mode before full enforcement.

Serverless egress control is supported with the following serverless products: notebooks, workflows, SQL warehouses, Lakeflow pipelines, Model Serving, Data Quality Monitoring, and Databricks Apps with limited support.

Model Serving endpoints that call external models are also subject to serverless egress control. When a workspace uses restricted access, add the external model provider's DNS names as allowed destinations in the network policy so that the endpoint can reach the provider.

MCP Services are subject to serverless egress control in the same way. Calls to an external MCP server egress through the workspace's serverless compute plane, so when a workspace uses restricted access, add the MCP server's DNS names as allowed destinations. This includes the Databricks-provided `system.ai.*` MCP Services, which each reach their own destination. See [Network access](<../12_Unity_Gateway/authentication_networking.md#networking>).

Note

Enabling egress restrictions on a workspace prevents Databricks Apps from accessing unauthorized resources. However, implementing egress restrictions could affect application functionality.

## Network policy overview

A network policy is a configuration object applied at the account level. While a single network policy can be associated with multiple workspaces, each workspace can only be linked to one policy at a time.

Network policies define the network access mode for serverless workloads within the associated workspaces. There are two primary modes:

- **Full Access**: Serverless workloads have unrestricted outbound access to the internet and other network resources.
- **Restricted Access**: Outbound access is limited to:
  - Unity Catalog external locations: External locations configured in Unity Catalog that are accessible from the workspace. The Unity Catalog region must be the same as the Azure storage account region.
  - Explicitly defined destinations: FQDNs and Azure storage account are listed in the network policy.

Note

**Full access** governs outbound network access only. Setting a policy to **Full access** does not grant cross-workspace access: serverless workloads can still only reach the workspace APIs of the workspace they run in. Cross-workspace access is controlled separately and is not affected by the network access mode.

You can also allow specific Azure Databricks workspaces as destinations by listing them in the network policy. This is the egress side of cross-workspace access: a request is allowed only when both the source workspace's egress rules and the destination workspace's ingress rules permit it. See [Cross-workspace access](<cross_workspace_access.md>).

Policies do not just govern outbound access. They can also include ingress controls, which determine how network traffic enters the system. For details on configuring ingress controls, see [Context-based ingress control](<context_based_ingress/_index.md>).

## Security posture

When a network policy is set to restricted access mode, outbound network connections from serverless workloads are tightly controlled.

| Behavior | Details |
| --- | --- |
| Deny by default outbound connectivity | Serverless workloads only have access to the following: destinations configured through Unity Catalog external locations, which are allowed by default, FQDNs or storage locations defined in the policy, and workspace APIs of the same workspace as the workload. The Unity Catalog region must be the same as the Azure storage account region. Cross-workspace access is denied. |
| No direct storage access | Direct access from user code in UDFs and notebooks is prohibited. Instead, use Databricks abstractions like Unity Catalog or DBFS mounts. DBFS mounts allow secure access to data in Azure storage account listed in the network policy. |
| Implicitly allowed destinations | You can always access the Azure storage account associated with your workspace, essential system tables, and sample datasets (read-only). |
| Policy enforcement for private endpoints | Outbound access through private endpoints is also subject to the rules defined in the network policy. The destination must be listed either in Unity Catalog or within the policy. This ensures consistent security enforcement across all network access methods. |
