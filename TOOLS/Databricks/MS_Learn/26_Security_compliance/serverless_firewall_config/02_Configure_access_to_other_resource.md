---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/serverless_firewall_config/02_Configure_access_to_other_resource"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-firewall-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a firewall for serverless compute access - Configure access to other resources using outbound IP addresses

[← Configure an Azure network security perimeter for Azure storage accounts](<01_Configure_an_Azure_network_securit.md>) · [overview ↑](<_index.md>) · section 2/2 of [Configure a firewall for serverless compute access](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Configure firewalls so Azure Databricks serverless compute can reach your S3, Azure storage, Google Cloud, and other firewalled resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-firewall-config](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-firewall-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Important

The legacy list of stable IPs was decommissioned. If you use legacy IPs, migrate to the new method.

See [Outbound IPs for serverless compute firewall preview](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#azure-serverless-outbound-ips).

Until you migrate, serverless compute might return a `403 Forbidden` error when it tries to access your resources.

For resources other than Azure storage accounts in the same region as your workspace, serverless compute uses public IP addresses to reach your resources.

To allow serverless to access resources with firewalls, you must add the CIDR blocks published by Azure Databricks to your allowlist. For more information about published outbound IP addresses, see [Outbound IPs for serverless compute firewall preview](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#azure-serverless-outbound-ips).

### Find the outbound IP addresses for your environment

1. Download [`ip-ranges.json`](https://www.databricks.com/networking/v1/ip-ranges.json).
2. Filter the JSON to the entries that apply to your workspace. Keep only entries where:
   - `service` is `Databricks`
   - `type` is `outbound`
   - `region` matches your workspace region
   - `platform` matches `azure`
3. Allowlist the `ipv4Prefixes` (CIDR blocks) from the matching entries in your resource firewall.

### Automate updates to keep your allowlist current

You must automate updates to your allowlist. Azure Databricks changes these IPs over time, so a static, one-time copy eventually breaks serverless connectivity. Updates publish as often as once every 30 days, new IPs become active as soon as 60 days after publication, and new regions are added periodically. To keep your allowlist current:

1. Fetch [`ip-ranges.json`](https://www.databricks.com/networking/v1/ip-ranges.json) on a schedule (for example, every 30 days).
2. Compare its `timestampSeconds` field against your saved copy to detect changes.
3. If it changed, check whether the IPs for your `platform` and `region` changed.
4. Update your firewall allowlist with any new IPs.
5. Save the file for the next comparison.

## Considerations

Review the following considerations before you configure a firewall for serverless compute:

- Configuring a firewall also affects connectivity from classic compute resources. You must also update your resource access rules to allow the IPs for connections from classic compute resources.
- Allow time for firewall rule propagation before testing connectivity from serverless compute.
- Serverless compute connects to your resources from IPv4 addresses. It can't connect to resources that are reachable only over IPv6.

## Next steps

| Resource | Description |
| --- | --- |
| [Configure private connectivity to resources in your VNet](<../pl_to_internal_network.md>) | Use PrivateLink to establish secure and isolated access to resources in your VNet from serverless compute. |
| [Manage private endpoint rules](<../manage_private_endpoint_rules.md>) | View, update, and remove private endpoint rules for your network connectivity configuration. |
