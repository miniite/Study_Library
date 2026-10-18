---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/manage_network_policies/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage network policies for serverless egress control - Requirements

[← overview](<_index.md>) · [Configure network policies →](<02_Configure_network_policies.md>) · section 1/7 of [Manage network policies for serverless egress control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Configure and manage network policies to control outbound network connections from serverless workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Azure

- Your Azure Databricks workspace must be on the Premium tier.

### Azure China

- Your Azure Databricks workspace must be on the Premium tier.
- Serverless egress control is supported only in the China North 3 region. Your workspace must be in China North 3.
- Access network policies from the Azure China account console at [accounts.databricks.azure.cn](https://accounts.databricks.azure.cn).

- Permissions for managing network policies are restricted to account admins.

## Accessing network policies

To create, view, and update network policies in your account:

1. From the [account console](https://accounts.azuredatabricks.net), click **Security**.
2. Click the **Networking** tab.
3. Under **Policies**, click **Context-based ingress & egress control**.

## Create a network policy

1. Click **Create new network policy**.
2. Enter a **Policy name**.
3. Click the **Egress** tab.

   To set ingress rules, see [Configure ingress rules](<../manage_ingress_workspace/_index.md>).
4. Choose a network access mode:

   - **Allow access to all destinations**: Unrestricted outbound internet access. If you choose **Full access**, outbound internet access remains unrestricted.
   - **Restricted access to specific destinations**: Outbound access is limited to specified destinations.

![Network policy details.](<../../_media/seg_policy_a87d19_be3a59.png>)
