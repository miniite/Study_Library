---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/configure_private_network_gateway/02_Set_up_a_private_network_gateway"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a private network gateway - Set up a private network gateway

[← Requirements](<01_Requirements.md>) · [Manage a gateway →](<03_Manage_a_gateway.md>) · section 2/4 of [Configure a private network gateway](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Configure a private network gateway to connect Databricks serverless compute to resources in your virtual network and on-premises networks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/private-network-gateway/configure-private-network-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the account console, open **Security > Network connectivity configurations**, select an NCC, and open the **Private network gateway** tab. Click **Add private network gateway** and follow the prompts to configure the delegated subnet, optional custom DNS resolvers, bandwidth, and traffic mode. After the gateway is established, attach the NCC to your workspaces.

For Terraform, use the `databricks_private_network_gateway` resource with an account-level [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) configuration.

The REST API steps below use `/api/networking/v1/` for gateway operations. NCC creation and workspace attachment continue to use `/api/2.0/accounts/...`.

### Create or select an NCC

If you already have an NCC in the region you want to use, skip this step.

First, obtain an OAuth access token using a service principal that has the account admin role. An account admin creates the service principal in the account console beforehand. To request the token, run the following:

```bash
curl --location 'https://accounts.azuredatabricks.net/oidc/accounts/{account_id}/v1/token' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --header 'Authorization: Basic <base64(client_id:client_secret)>' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'scope=all-apis'
```

To create an NCC, run the following:

```bash
curl --request POST \
  'https://accounts.azuredatabricks.net/api/2.0/accounts/{account_id}/network-connectivity-configs' \
  --header 'Authorization: Bearer <access_token>' \
  --header 'Content-Type: application/json' \
  --data '{ "name": "my-ncc", "region": "eastus2" }'
```

Save the `network_connectivity_config_id` from the response.

### Delegate a subnet to Databricks

The gateway injects into a subnet in your VNet to establish the tunnel. Delegate this subnet to `Microsoft.Databricks/workspaces` before you create the gateway.

1. In the Azure portal, go to your target VNet.
2. Click **Subnets** in the left sidebar.
3. Select a subnet dedicated to the gateway, or create a new one. This subnet must not be used by any other resource.
4. Under **Subnet delegation**, select `Microsoft.Databricks/workspaces`.
5. Click **Save**.

   The delegated subnet must be in the same Azure region as your NCC and target workspaces, and must have enough IP addresses for the gateway nodes. A `/28` or larger is recommended.

### Create the private network gateway

Creating a gateway from the account console REST API requires an OAuth access token from a service principal with client credentials, created beforehand by an account admin in the account console.

To create the gateway, send a POST request to the `private-network-gateways` endpoint under your NCC. The request body accepts the following fields:

- **`display_name`** (required): A human-readable name for the gateway.
- **`azure_cloud_connection.gateway_subnet.resource_id`** (required): The full Azure resource ID of the subnet you delegated in the previous step.
- **`private_dns_resolvers`** (optional): Databricks recommends omitting this field or setting it to `[]` to use Azure-provided DNS. Specify custom DNS resolvers only if needed, using entries such as `{ "resolver_type": "IP_ADDRESS", "value": "10.0.0.4" }`.
- **`bandwidth_tier_gigabits_per_second`** (required): The provisioned bandwidth tier. Choose `10`, `30`, `50`, or `100`.
- **`traffic_mode`** (required): `SPECIFIC_DESTINATIONS` or `ALL_TRAFFIC`. See [Traffic modes](<../private_network_gateway.md#traffic-modes>).
- **`destinations`** (required when `traffic_mode` is `SPECIFIC_DESTINATIONS`): The DNS names to route through the gateway.

To make gateway creation idempotent, add the optional `request_id` query parameter to the POST URL, such as `?request_id={request_id}`. Use a unique ID for each new gateway and reuse it when retrying the same request to return the original operation without creating another gateway.

To create a gateway in `SPECIFIC_DESTINATIONS` mode, run the following:

```bash
curl --request POST \
  'https://accounts.azuredatabricks.net/api/networking/v1/accounts/{account_id}/network-connectivity-configs/{network_connectivity_config_id}/private-network-gateways' \
  --header 'Authorization: Bearer <access_token>' \
  --header 'Content-Type: application/json' \
  --data '{
    "display_name": "my-azure-png",
    "bandwidth_tier_gigabits_per_second": 30,
    "traffic_mode": "SPECIFIC_DESTINATIONS",
    "azure_cloud_connection": {
      "gateway_subnet": {
        "resource_id": "/subscriptions/{subscription_id}/resourceGroups/{resource_group}/providers/Microsoft.Network/virtualNetworks/{vnet_name}/subnets/{subnet_name}"
      }
    },
    "private_dns_resolvers": [],
    "destinations": [
      { "destination_type": "DNS_NAME", "value": "myserver.internal.contoso.com" }
    ]
  }'
```

The response is a long-running operation. Save its `name`, which has the form `accounts/{account_id}/network-connectivity-configs/{network_connectivity_config_id}/private-network-gateways/{gateway_id}/operations/{operation_id}`. This operation name is different from the gateway's resource name.

For example, a pending operation includes the following fields:

```json
{
  "name": "accounts/{account_id}/network-connectivity-configs/{network_connectivity_config_id}/private-network-gateways/{gateway_id}/operations/{operation_id}",
  "done": false
}
```

### Confirm the gateway is established

To poll the create operation, replace `{operation_name}` with the complete value of the top-level `name` field in the create response. This value starts with `accounts/` and ends with `operations/{operation_id}`. Append it to `https://accounts.azuredatabricks.net/api/networking/v1/` as shown below:

```bash
curl --request GET \
  'https://accounts.azuredatabricks.net/api/networking/v1/{operation_name}' \
  --header 'Authorization: Bearer <access_token>'
```

Wait until `done` is `true`. If the operation contains `error`, resolve the provisioning issue. If it contains `response`, the gateway is established. A successful operation includes the following fields:

```json
{
  "name": "accounts/{account_id}/network-connectivity-configs/{network_connectivity_config_id}/private-network-gateways/{gateway_id}/operations/{operation_id}",
  "done": true,
  "response": {
    "name": "accounts/{account_id}/network-connectivity-configs/{network_connectivity_config_id}/private-network-gateways/{gateway_id}",
    "display_name": "my-azure-png",
    "state": "ESTABLISHED",
    "bandwidth_tier_gigabits_per_second": 30
  }
}
```

Save `response.name` as `{gateway_name}`. To retrieve the gateway later, use its complete resource name:

```bash
curl --request GET \
  'https://accounts.azuredatabricks.net/api/networking/v1/{gateway_name}' \
  --header 'Authorization: Bearer <access_token>'
```

The GET response is the gateway resource itself, without the operation wrapper.

### Attach the NCC to your workspaces

If your workspace is already attached to the NCC, skip this step. An NCC is a regional object and can attach only to workspaces in the same region.

In the account console, go to **Workspaces**, select the workspace, click **Update Workspace**, and under **network connectivity configuration**, select your NCC. Repeat for each workspace that should use the gateway.

You can also attach the NCC using the account REST API:

```bash
curl --request PATCH \
  'https://accounts.azuredatabricks.net/api/2.0/accounts/{account_id}/workspaces/{workspace_id}' \
  --header 'Authorization: Bearer <access_token>' \
  --header 'Content-Type: application/json' \
  --data '{ "network_connectivity_config_id": "{network_connectivity_config_id}" }'
```

## DNS configuration

Databricks recommends omitting `private_dns_resolvers` or setting it to `[]` to use Azure-provided DNS for public hostnames and private DNS zones linked to your VNet. If you specify custom resolvers, they must be reachable from the gateway subnet.

If your private resources are registered in an Azure private DNS zone, link that zone to the VNet that contains the gateway subnet so the hostnames resolve correctly. If you have private DNS zones with overlapping names, use your own resolver instead.
