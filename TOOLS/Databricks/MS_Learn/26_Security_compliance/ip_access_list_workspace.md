---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/ip_access_list_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list-workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure IP access lists for workspaces

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list-workspace)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to limit Azure Databricks workspace access to the authorized IP addresses only.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list-workspace](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list-workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to configure IP access lists for Azure Databricks workspaces. This article discusses the most common tasks you can perform using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

You can also use the [IP Access Lists API](https://docs.databricks.com/api/workspace/ipaccesslists).

Note

Workspace IP access lists and account-level context-based ingress controls are enforced together. A request must be allowed by both controls to succeed.

Context-based ingress controls provide finer-grained security by combining identity, request type, and network source conditions. It is configured at the account level and a single policy can govern multiple workspaces, ensuring consistent enforcement across your organization. Databricks recommends using context-based ingress controls as your primary method for managing access. See [Context-based ingress control](<context_based_ingress/_index.md>).

If your workspaces have IP access lists configured, Databricks recommends migrating to context-based ingress. See [Migrate workspace IP access lists to context-based ingress](<migrate_to_context_based_ingress/_index.md>).

Workspace IP access lists can still be used to add an additional layer of restriction based only on IP address, but they cannot expand access beyond what context-based ingress allows.

## Requirements

- This feature requires the [Premium plan](https://databricks.com/product/pricing/platform-addons).

- IP access lists support only Internet Protocol version 4 (IPv4) addresses.

- If you enable [secure cluster connectivity](<secure_cluster_connectivity/_index.md>) on a workspace, any public IPs that the compute plane uses to access the control plane must either be added to an allow list or you must configure configure [back-end Private Link](<privatelink_concepts/_index.md>). Otherwise, classic compute resources cannot launch.

  For example, if you enable secure cluster connectivity on a workspace that uses VNet Injection, Databricks recommends that your workspace has a stable egress public IP. That public IP and any others must be present in an allow list. See [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<vnet_inject/_index.md>). Alternatively, if you use a Azure Databricks-managed VNet and you configure the managed NAT gateway to access public IPs, those IPs must be present in an allow list. For more information, see the [Databricks Community post](https://community.databricks.com/t5/product-platform-updates/action-required-azure-update-outbound-connectivity-for-classic/ba-p/70060).

## Check if your workspace has the IP access list feature enabled

To check if your workspace has the IP access list feature enabled:

```bash
databricks workspace-conf get-status enableIpAccessLists
```

## Enable or disable the IP access list feature for a workspace

In a JSON request body, specify `enableIpAccessLists` as `true` (enabled) or `false` (disabled).

```bash
databricks workspace-conf set-status --json '{
  "enableIpAccessLists": "true"
}'
```

## Add an IP access list

When the IP access lists feature is enabled and there are no allow lists or block lists for the workspace, all IP addresses are allowed. Adding IP addresses to the allow list blocks all IP addresses that are not on the list. Review the changes carefully to avoid unintended access restrictions.

Any public IPs that the compute plane uses to access the control plane should be added to an allow list.

IP access lists have a label, which is a name for the list, and a list type. The list type is either `ALLOW` (allow list) or `BLOCK` (a block list, which means exclude even if in allow list).

For example, to add an allow list:

```bash
databricks ip-access-lists create --json '{
  "label": "office",
  "list_type": "ALLOW",
  "ip_addresses": [
    "1.1.1.0/24",
    "2.2.2.2/32"
  ]
}'
```

## List IP access lists

```bash
databricks ip-access-lists list
```

## Update an IP access list

Specify at least one of the following values to update:

- `label` — Label for this list.
- `list_type` — Either `ALLOW` (allow list) or `BLOCK` (block list, which means exclude even if in allow list).
- `ip_addresses` — A JSON array of IP addresses and CIDR ranges, as String values.
- `enabled` — Specifies whether this list is enabled. Pass `true` or `false`.

The response is a copy of the object that you passed in with additional fields for the ID and modification dates.

For example, to disable a list:

```bash
databricks  ip-access-lists update <list-id> --json '{
  "enabled": false
}'
```

## Delete an IP access list

To delete an IP access:

```bash
databricks  ip-access-lists delete <list-id>
```

## Next steps

| Resource | Description |
| --- | --- |
| [Configure IP access lists for the account console](<ip_access_list_account.md>) | Set up IP restrictions for account console access to control which networks can access account-level settings and APIs. |
| [Private Link concepts](<privatelink_concepts/_index.md>) | Use Private Link to establish secure and isolated access to Azure services from your virtual network, bypassing the public internet. |
| [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<vnet_inject/_index.md>) | Set up VNet injection with stable egress public IP for enhanced network security. |
