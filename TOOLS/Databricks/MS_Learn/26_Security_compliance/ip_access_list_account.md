---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/ip_access_list_account"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list-account"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure IP access lists for the account console

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list-account)

<!-- explainer:start -->
> **From Microsoft Learn** - Restrict Azure Databricks account console access to trusted IP addresses and CIDR ranges using account-level IP access lists with allow and block rules.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list-account](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list-account); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account-level IP access lists control which IP addresses can reach the Azure Databricks account console, so account admins can allow only trusted networks. You can also use the [Account IP Access Lists API](https://docs.databricks.com/api/account/accountipaccesslists). To configure IP access lists for a Azure Databricks workspace, see [Configure IP access lists for workspaces](<ip_access_list_workspace.md>).

## Requirements

- This feature requires the [Premium plan](https://databricks.com/product/pricing/platform-addons).

- IP access lists support only Internet Protocol version 4 (IPv4) addresses.

Note

If you have serverless jobs, notebooks, or other serverless compute resources that interact with the Azure Databricks account console and you have enabled account-level IP access lists, requests from serverless compute originate from internal Azure Databricks addresses that you can't add to your allowlist. As a result, these requests might be blocked. To allow serverless access, contact your Azure Databricks account team to arrange an account-level exemption.

## Enable IP access lists

Account admins can enable and disable IP access lists for account console. When IP access lists is enabled, users can only access the account console through IPs on the allow list. When IP access lists is disabled, all existing allow lists or block lists are ignored and all IP addresses can access the account console. By default, new IP access lists for the account console take effect within a few minutes.

1. In the sidebar, click **Security**.
2. Under **Policies**, select **Account console IP access list**.
3. Set the **Enabled/disabled** toggle to **Enabled**.

## Add an IP access list

1. In the sidebar, click **Security**.
2. Under **Policies**, select **Account console IP access list**.
3. Click **Add rule**.

   ![IP access lists add rule](<../_media/add_ip_access_rule_68c853_726325.png>)
4. Choose whether to make an **ALLOW** or **BLOCK** list.
5. In the label field, add a human-readable label.
6. Add one or more IP addresses or CIDR IP ranges, with commas separating them.
7. Click **Add rule**.

## Delete an IP access list

1. In the sidebar, click **Security**.
2. Under **Policies**, select **Account console IP access list**.
3. On the row for the rule, click the kebab menu ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) on the right, and select **Delete**.
4. Confirm deletion in the confirmation popup that appears.

## Disable an IP access list

1. In the sidebar, click **Security**.
2. Under **Policies**, select **Account console IP access list**.
3. In the **Status** column, click the **Enabled** button to toggle between enabled and disabled.

## Update an IP access list

1. In the sidebar, click **Security**.
2. Under **Policies**, select **Account console IP access list**.
3. On the row for the rule, click the kebab menu ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) on the right, and select **Update**.
4. Update any fields.
5. Click **Update rule**.

Note

IP access lists does not support Azure management groups, Azure Government, or Azure Mooncake.

## Next steps

| Resource | Description |
| --- | --- |
| [Configure IP access lists for workspaces](<ip_access_list_workspace.md>) | Implement IP restrictions for workspace access to control which networks can connect to your Azure Databricks workspaces. |
| [Private Link concepts](<privatelink_concepts/_index.md>) | Use Private Link to establish secure and isolated access to Azure services from your virtual network, bypassing the public internet. |
| [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<vnet_inject/_index.md>) | Set up VNet injection with stable egress public IP for enhanced network security. |
