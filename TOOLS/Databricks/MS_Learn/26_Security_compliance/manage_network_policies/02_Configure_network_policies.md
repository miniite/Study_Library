---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/manage_network_policies/02_Configure_network_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage network policies for serverless egress control - Configure network policies

[← Requirements](<01_Requirements.md>) · [Restart or redeploy serverless workloads →](<03_Restart_or_redeploy_serverless_wor.md>) · section 2/7 of [Manage network policies for serverless egress control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Configure and manage network policies to control outbound network connections from serverless workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following steps outline optional settings for restricted access mode:

- [Set egress rules](#set)
- [Policy enforcement](#enforce)
- [Block internet destinations](#block)

### Set egress rules

Before setting egress rules, note:

- When using an S3 bucket in your metastore, you must use the [REST API](https://docs.databricks.com/api/account/networkpolicies/updatenetworkpolicyrpc#egress-network_access-allowed_storage_destinations) to explicitly add the bucket to your egress allowlist for access to succeed.
- The maximum number of supported destinations is 2500.
- The number of storage destinations (`allowed_storage_destinations`) that can be added is limited to 100 per policy.
- The number of FQDNs that can be added as allowed domains is limited to 100 per policy.

- Domains added as Private Link entries for a load balancer are implicitly allowlisted in network policies. When a domain is removed or the private endpoint is deleted, it might take up to 24 hours for network policy controls to fully enforce the change. See [Configure private connectivity to resources in your VNet](<../pl_to_internal_network.md>).
- OpenSharing buckets are implicitly allowlisted in network policies.

Note

Implicit allowlisting for Unity Catalog connections is deprecated. For those accounts containing workspaces that were using implicit allowlisting prior to deprecation, this behavior will remain in effect for a limited transition period.

1. To grant your serverless compute access to additional domains, click **Add destination** above the **Allowed domains** list.

   ![Add internet destination.](<../../_media/add_fqdn_f7d605_8d4a84.png>)

   The FQDN filter allows access to all domains that share the same IP address.

   Note

   Model serving provisioned throughput endpoints don't support granular FQDN filtering. When you set network access to restricted, all internet access is blocked for these endpoints.
2. To allow your workspace to access additional Azure storage accounts, click the **Add destination** button above the **Allowed storage destinations** list.

   ![Add storage destination.](<../../_media/add_azure_storage_e257ca_302ba1.png>)

Note

Direct access to cloud storage services from user code containers, such as REPLs or UDFs, is not permitted by default. To enable this access, add the storage resource's FQDN under **Allowed Domains** in your policy. Adding only the storage resource's base domain could inadvertently grant access to all storage resources in the region.

### Policy enforcement

Dry-run mode allows you to test your policy configuration and monitor outbound connections without disrupting access to resources. When dry-run mode is enabled, requests that violate the policy are logged but not blocked. You can select from the following options:

1. **Databricks SQL**: Databricks SQL warehouses operate in dry-run mode.
2. **AI model serving**: Model serving endpoints operate in dry-run mode.
3. **All products**: All Azure Databricks services operate in dry-run mode, overriding all other selections.

   ![Dry run mode for network policies.](<../../_media/dry_run_mode_ed1bf7_9f5284.png>)

Note

Outbound calls to external models and to MCP Services are put in dry-run mode only by the **All products** option. Selecting **Databricks SQL** or **AI model serving** leaves those calls enforced, so they are still blocked when they violate the policy. See [Network access](<../../12_Unity_Gateway/authentication_networking.md#networking>).

Note

In Azure China, you can't enable dry-run mode for individual products. Only the **All products** option is available: either all products run in dry-run mode, or the policy is enforced for all products.

### Block internet destinations

Note

This feature is in Public Preview and available to SEG-eligible workspaces. For workspaces on the Premium tier that are not yet SEG-eligible, blocked destinations are supported only in the default policy when network access is set to **Full access**.

Block specific internet destinations from your serverless workloads. Use blocked destinations as a lightweight alternative to **Restricted access** mode for blocking known-bad domains without switching the overall enforcement mode.

Configure blocked destinations through the [network policies REST API](https://docs.databricks.com/api/account/networkpolicies/updatenetworkpolicyrpc). The API requires an account admin OAuth token. Personal access tokens are not supported for account-level APIs.

See [OAuth machine-to-machine authentication](<../../23_Developers/oauth_m2m/_index.md>).

Blocked destinations behave as follows:

- Each entry specifies a `destination` (a fully qualified domain name, or FQDN) and an `internet_destination_type` of `DNS_NAME`.
- IP ranges and storage destinations are not supported.
- Blocked destinations are always enforced regardless of the policy's network access mode.
- Blocked destinations take precedence over allowed destinations.
- The API rejects configurations where an allowed destination is a subdomain of a blocked destination. However, the "allow broadly, block narrowly" pattern is permitted (for example, allowing `example.com` and blocking `api.example.com`).

Denials are logged to the `system.access.outbound_network` table in Unity Catalog even when network access is set to **Full access**. See [Check denial logs](#denial).

To block an internet destination:

1. Retrieve your network policy. Run the following command:

   Replace `<ACCOUNT_HOST>` with `accounts.azuredatabricks.net`.

   ```bash
   curl --location --request GET \
     'https://<ACCOUNT_HOST>/api/2.0/accounts/<ACCOUNT_ID>/network-policies/<NETWORK_POLICY_ID>' \
     --header 'Authorization: Bearer <OAUTH_TOKEN>'
   ```

   Save the response body as `network-policy.json`.
2. Edit `network-policy.json` to add `blocked_internet_destinations` under `egress.network_access`. The following example blocks a single domain in **Full access** mode:

   ```json
   {
     "network_policy_id": "my-policy",
     "account_id": "...",
     "egress": {
       "network_access": {
         "restriction_mode": "FULL_ACCESS",
         "blocked_internet_destinations": [
           {
             "destination": "malicious-domain.example.com",
             "internet_destination_type": "DNS_NAME"
           }
         ]
       }
     }
   }
   ```
3. Submit the updated policy with a `PUT` request to the same endpoint using the following command. The `PUT` body must contain the full network policy. Any fields you omit are cleared.

   ```bash
   curl --location --request PUT \
     'https://<ACCOUNT_HOST>/api/2.0/accounts/<ACCOUNT_ID>/network-policies/<NETWORK_POLICY_ID>' \
     --header 'Content-Type: application/json' \
     --header 'Authorization: Bearer <OAUTH_TOKEN>' \
     --data @network-policy.json
   ```

You can also manage network policies with the Databricks CLI using `databricks account network-policies update-network-policy-rpc`, or with the Terraform `databricks_account_network_policy` resource. See [`account network-policies` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/account-network-policies-commands).

### Allow cross-workspace Databricks destinations

To allow specific Azure Databricks workspaces as destinations for your serverless workloads, configure cross-workspace egress access. See [Configure cross-workspace egress access](<../cross_workspace_access.md#cross-workspace-egress>).

## Update the default policy

Each Azure Databricks account includes a **default policy**. The **default policy** is associated with all workspaces with no explicit network policy assignment, including newly created workspaces. You can modify this policy, but it cannot be deleted.

Default policies are only applied to workspaces with at least Premium tier.

## Associate a network policy to workspaces

If you have updated your default policy with additional configurations, they are automatically applied to workspaces that do not have an existing network policy.

Your workspace must be in Premium tier.

To associate your workspace with a different policy, do the following:

1. Select a workspace.
2. In **Network Policy**, click **Update network policy**.
3. Select the desired network policy from the list.
4. Click **Apply policy**.

![Update network policy.](<../../_media/workspace_seg_f6f5f1_24cb49.png>)

## Apply network policy changes

Most network configuration updates automatically propagate to your serverless compute in ten minutes. This includes:

- Adding a new Unity Catalog external location or connection.
- Attaching your workspace to a different metastore.
- Changing the allowed storage or internet destinations.

Note

You must restart your compute if you modify the internet access or dry-run mode setting.
