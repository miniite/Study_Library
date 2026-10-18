---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/configure_private_network_gateway/03_Manage_a_gateway"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a private network gateway - Manage a gateway

[← Set up a private network gateway](<02_Set_up_a_private_network_gateway.md>) · [Troubleshooting →](<04_Troubleshooting.md>) · section 3/4 of [Configure a private network gateway](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Configure a private network gateway to connect Databricks serverless compute to resources in your virtual network and on-premises networks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can update, delete, and list gateways with the account REST API.

### Update a gateway

You can update `display_name`, `destinations`, `private_dns_resolvers`, `traffic_mode`, and `bandwidth_tier_gigabits_per_second` in place with a PATCH request. The `update_mask` query parameter is required and specifies which fields to update. When you switch `traffic_mode` to `ALL_TRAFFIC`, clear `destinations` in the same request. When you switch to `SPECIFIC_DESTINATIONS`, include the destinations to route. To change the gateway subnet, delete the gateway and create a new one.

To switch from custom DNS resolvers to Azure-provided DNS, include `private_dns_resolvers` in `update_mask` and set `private_dns_resolvers` to `[]`.

To update the destinations and traffic mode, run the following:

```bash
curl --request PATCH \
  'https://accounts.azuredatabricks.net/api/networking/v1/accounts/{account_id}/network-connectivity-configs/{network_connectivity_config_id}/private-network-gateways/{gateway_id}?update_mask=destinations,traffic_mode' \
  --header 'Authorization: Bearer <access_token>' \
  --header 'Content-Type: application/json' \
  --data '{ "destinations": [ { "destination_type": "DNS_NAME", "value": "onprem-db2.corp.contoso.com" } ], "traffic_mode": "SPECIFIC_DESTINATIONS" }'
```

The update response is the gateway resource itself. It is not wrapped in a `private_network_gateway` field.

To change the bandwidth tier, include `bandwidth_tier_gigabits_per_second` in the update mask:

```bash
curl --request PATCH \
  'https://accounts.azuredatabricks.net/api/networking/v1/accounts/{account_id}/network-connectivity-configs/{network_connectivity_config_id}/private-network-gateways/{gateway_id}?update_mask=bandwidth_tier_gigabits_per_second' \
  --header 'Authorization: Bearer <access_token>' \
  --header 'Content-Type: application/json' \
  --data '{ "bandwidth_tier_gigabits_per_second": 100 }'
```

Bandwidth changes take effect asynchronously. A successful update response confirms the requested tier, but does not mean that the new capacity is available. The API does not provide a signal that indicates when the gateway reaches the requested capacity.

### Delete a gateway

Warning

Deleting a gateway cuts off connectivity to the private resources that depend on it. Confirm that no active workloads rely on the gateway before you delete it.

To delete the gateway, send a DELETE request to the gateway endpoint under your NCC:

```bash
curl --request DELETE \
  'https://accounts.azuredatabricks.net/api/networking/v1/accounts/{account_id}/network-connectivity-configs/{network_connectivity_config_id}/private-network-gateways/{gateway_id}' \
  --header 'Authorization: Bearer <access_token>'
```

The delete response is empty. Subsequent get requests return `NOT_FOUND`, and the gateway is omitted from list responses while infrastructure cleanup continues. Delete does not return an operation to poll.

### List gateways

To list the private network gateways in an NCC, send a GET request to the gateway endpoint under your NCC:

```bash
curl --request GET \
  'https://accounts.azuredatabricks.net/api/networking/v1/accounts/{account_id}/network-connectivity-configs/{network_connectivity_config_id}/private-network-gateways' \
  --header 'Authorization: Bearer <access_token>'
```

Read gateways from the `private_network_gateways` array. If the response includes `next_page_token`, pass that value as the `page_token` query parameter in the next list request.

### Gateway states

A gateway reports one of the following states:

| State | Description |
| --- | --- |
| `CREATING` | Azure Databricks is creating the gateway network interface in your subnet. |
| `ESTABLISHED` | The gateway is ready to route traffic. |
| `FAILED` | The gateway could not be provisioned. This state is terminal: delete the gateway and create a new one after fixing the underlying cause, such as an unsupported region or Availability Zone. |
