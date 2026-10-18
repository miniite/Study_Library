---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/configure_private_network_gateway/04_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a private network gateway - Troubleshooting

[← Manage a gateway](<03_Manage_a_gateway.md>) · [overview ↑](<_index.md>) · section 4/4 of [Configure a private network gateway](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Configure a private network gateway to connect Databricks serverless compute to resources in your virtual network and on-premises networks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a workload can't connect to a required endpoint through the gateway, use the following table to diagnose common issues.

| Issue | Cause | Resolution |
| --- | --- | --- |
| Gateway stays `CREATING` for more than 10 minutes | Subnet delegation is missing or misconfigured, or there isn't enough IP space | Verify the subnet is delegated to `Microsoft.Databricks/workspaces` and is at least `/28`. Contact your account team if the issue persists. |
| DNS resolution fails with `SERVFAIL` or `NXDOMAIN` | The private DNS resolver isn't reachable from the gateway subnet, or the private DNS zone isn't linked to the correct VNet | Confirm the resolver IP is reachable from within the delegated subnet, and that the private DNS zone is linked to the VNet that contains the gateway subnet. |
| DNS resolves but the connection times out | NSG rules are blocking traffic on the gateway subnet or the destination subnet | Check the NSG inbound and outbound rules on both the gateway subnet and the destination resource, and verify the destination is reachable from the same VNet. |
| A JDBC or database connection fails despite DNS resolving | A database-side firewall or authentication policy is blocking connections from the gateway | Verify the database allows connections from the gateway subnet's IP range, and check the database firewall and access control configuration. |
| The gateway is `ESTABLISHED` but traffic still doesn't flow | The destination `DNS_NAME` isn't added to the gateway, or the gateway is attached to an NCC that isn't bound to the workspace | Check the destinations configured on the gateway, and confirm the NCC is attached to the source workspace. |
| Traffic to an Azure-managed service, such as Azure SQL Database or Key Vault, doesn't go through the gateway | The `DNS_NAME` matches an Azure service endpoint suffix, so traffic takes the service endpoint path instead | Check the `DNS_NAME` against the service endpoint suffix list. For private-only resources, add a more specific `DNS_NAME` to the gateway. |
| Traffic is dropped even though the FQDN is configured on the gateway | A [serverless egress gateway](<../network_policies.md>) (SEG) policy denies the destination and is evaluated before the private network gateway | Check the SEG allow lists for overlapping workspaces. |
