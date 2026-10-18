---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/ip_access_list"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage IP access lists

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to limit Azure Databricks workspace access to the authorized IP addresses only.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page introduces IP access lists for the Azure Databricks account and workspaces.

## IP access lists overview

Note

This feature requires the [Premium plan](https://databricks.com/product/pricing/platform-addons).

IP access lists enhance security by providing control over which networks can connect to your Azure Databricks account and workspaces. The default allows connections from any IP address.

- Restrict access based on the user's source IP address.
- Allow connections only from approved networks like corporate offices or VPNs.
- Block access attempts from insecure or public networks like coffee shops.

There are two IP access list features:

- IP access lists for the account console ([Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types)): Account admins can configure IP access lists for the account console to allow users to connect to the account console UI and account-level REST APIs only through a set of approved IP addresses. Account owners and account admins can use an account console UI or a REST API to configure allowed and blocked IP addresses and subnets. See [Configure IP access lists for the account console](<ip_access_list_account.md>).

- IP access lists for workspaces: Workspace admins can configure IP access lists for Azure Databricks workspaces to allow users to connect to the workspace or workspace-level APIs only through a set of approved IP addresses. Workspace admins use a REST API to configure allowed and blocked IP addresses and subnets. See [Configure IP access lists for workspaces](<ip_access_list_workspace.md>).

Note

If you use Private Link, IP access lists apply only to requests over the internet (public IP addresses). Private IP addresses from Private Link traffic cannot be blocked by IP access lists. To control who can access Azure Databricks using private link, you can check which private endpoints have been created See [Private Link concepts](<privatelink_concepts/_index.md>).

## Context-based ingress controls

While IP access lists filter requests based only on source IP addresses, context-based ingress controls let account admins combine multiple conditions (such as user identity, request type, and network source) into allow and deny rules. These policies provide more granular control over who can reach your workspace and from where.

Context-based ingress control is configured at the account level. A single policy can govern multiple workspaces, ensuring consistent enforcement across your organization.

Both controls apply together. A request must be allowed by the account-level context-based ingress policy and by any workspace IP access lists. Context-based ingress can restrict access based on identity or request scope, and IP access lists can restrict access based on network location. If either control blocks the request, access is denied.

See [Context-based ingress control](<context_based_ingress/_index.md>).

Note

Databricks recommends using context-based ingress controls as your primary method for managing access. If your workspaces have IP access lists configured, Databricks recommends migrating to context-based ingress. See [Migrate workspace IP access lists to context-based ingress](<migrate_to_context_based_ingress/_index.md>).

## How is access checked?

The IP access lists feature allows you to configure allow lists and block lists for the Azure Databricks account console and workspaces:

- Allow lists contain the set of IP addresses on the public internet that are allowed access. Allow multiple IP addresses explicitly or as entire subnets (for example `216.58.195.78/28`).
- Block lists contain the IP addresses or subnets to block, even if they are included in the allow list. You might use this feature if an allowed IP address range includes a smaller range of infrastructure IP addresses that in practice are outside the actual secure network perimeter.

When a connection is attempted:

1. First all block lists are checked. If the connection IP address matches any block list, the connection is rejected.
2. If the connection was not rejected by block lists, the IP address is compared with the allow lists. If there is at least one allow list, the connection is allowed only if the IP address matches an allow list. If there are no allow lists, all IP addresses are allowed.

If the feature is disabled, all access is allowed to your account or workspace.

![IP access list flow diagram](<../_media/ip_access_list_flow_56a8ff_82b4a8.png>)

For all allow lists and block lists combined, the account console supports a maximum of 1000 IP/CIDR values, where one CIDR counts as a single value.

Changes to IP access lists can take a few minutes to take effect.

## Next steps

| Resource | Description |
| --- | --- |
| [Configure IP access lists for the account console](<ip_access_list_account.md>) | Set up IP restrictions for account console access to control which networks can access account-level settings and APIs. |
| [Configure IP access lists for workspaces](<ip_access_list_workspace.md>) | Implement IP restrictions for workspace access to control which networks can connect to your Azure Databricks workspaces. |
| [Private Link concepts](<privatelink_concepts/_index.md>) | Use Private Link to establish secure and isolated access to Azure services from your virtual network, bypassing the public internet. |
